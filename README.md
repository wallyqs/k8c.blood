<p align="center">
  <img src="assets/logo-blood.webp" alt="k8c for Blood logo" width="480">
</p>

# k8c for Blood

Kubernetes client and `k8c-kubectl` CLI. Requires Blood 0.0.24 (zero package dependencies), a C compiler and the zlib headers. HTTPS loads the OpenSSL 3 library (`libssl.so.3`, or Homebrew's `openssl@3` on macOS).

Version 0.1.0 follows [client-go at cd977426cd2c](https://github.com/kubernetes/client-go/commit/cd977426cd2cf215e1437a2976dbba3e62e8ed29).

## Install

Create a program with `blood new pods`. In its directory, add the client and its
typed API:

```sh
blood pkg add github:wallyqs/k8c.blood@v0.1.0 --path k8c --caps Clock,Env,Fs,Net,Process,Random,Scheduler,Stdio,Tty --allow-ffi
blood pkg add github:wallyqs/k8c.blood@v0.1.0 --name k8c_typed --path typed --caps Clock,Env,Fs,Net,Process,Random,Scheduler,Stdio,Tty --allow-ffi
```

The flags approve the access to the host and the C code that the client needs.
Put the program below in `main.blood`.

## List pods

Reads `./kubeconfig` and prints up to 10 pod names in `default` (pass an empty path for in-cluster config or default `KUBECONFIG` / `~/.kube/config` rules):

```blood
namespace pods

pub fn main() fails { k8c.K8cError, std.sys.IoError } {
    provide { std.sys.Host, k8c.FileSystem.Os, k8c.Native } {
        let config = k8c.build_config_from_flags("", "./kubeconfig", .Null)?
        let client = k8c.Client.new(config)
        let options = k8c_typed.MetaV1ListOptions.new().with_limit(10)
        let page = k8c_typed.CoreV1PodsClient.new("default").list(mut client, options)?
        if page.error is .Some(error) { fail k8c.K8cError { message: k8c.value_to_json(error) } }
        let list = page.object ?? k8c_typed.CoreV1PodList.new()
        for pod in list.items() ?? [] {
            let meta = pod.metadata() ?? k8c_typed.MetaV1ObjectMeta.new()
            std.sys.Stdio.write_out("${meta.name() ?? ""}\n")?
        }
    }
}
```

Run with `blood run pods.main`.

## Examples

### Server-side apply

```blood
let data = k8c.value_from_json("{\"mode\":\"prod\"}")?
let cm = k8c_typed.new_apply_core_v1_config_map("app-config", "default", [("data", data)])?
let owner = k8c_typed.MetaV1ApplyOptions.new().with_field_manager("my-controller")
let res = k8c_typed.CoreV1ConfigMapsClient.new("default").apply(mut client, cm, owner)?
if res.error is .Some(status) { fail k8c.K8cError { message: k8c.value_to_json(status) } }
```

Typed methods return `ApiResult<T>`: local failures fail with `K8cError`, and Kubernetes `Status` errors populate `res.error` alongside `res.code`, `res.warnings`, and `res.body`.

### Watch pods

Stream pod events with automatic reconnect and bookmark recovery:

```blood
let pods = k8c_typed.CoreV1PodsClient.new("default")
let list = pods.list(mut client, k8c_typed.MetaV1ListOptions.new())?.object ?? k8c_typed.CoreV1PodList.new()
let meta = list.metadata() ?? k8c_typed.MetaV1ListMeta.new()
let options = k8c_typed.MetaV1ListOptions.new().with_resource_version(meta.resource_version() ?? "")
let watch = pods.retry_watch(client, options)?
defer watch.close()
while watch.next()? is .Some(event) {
    if event.object is .Some(pod) {
        let meta = pod.metadata() ?? k8c_typed.MetaV1ObjectMeta.new()
        std.sys.Stdio.write_out("${event.kind} ${meta.name() ?? ""}\n")?
    }
}
```

### Discovery and dynamic resources

Resolve any API kind or CRD at runtime and read paged lists:

```blood
let catalog = client.discover(.Map([]))?
let kind = k8c.value_from_json("{\"group\":\"apps\",\"kind\":\"Deployment\"}")?
let mapping = k8c.rest_mapping(catalog, kind)?
if k8c.Wire.from_wire<k8c_typed.MetaV1GroupVersionResource>(mapping) is .Some(gvr) {
    let deployments = k8c_typed.DynamicResource.new(gvr, "default")
    let page = deployments.list_pages(mut client, k8c.value_from_json("{\"page-size\":100}")?)?
}
```

### Raw REST requests

Pass ordered `rest.Request` builder calls for endpoints outside the typed clients:

```blood
let version = k8c.Client.request(mut client, k8c.value_from_json("[[\"absolute\",\"/version\"]]")?)?
```

### Offline kubeconfig

Parse, minify, redact, and serialize kubeconfigs without a cluster:

```blood
let cfg = k8c.kubeconfig_parse(raw_yaml)?
let yaml_text = k8c.kubeconfig_write(k8c.kubeconfig_redact(k8c.kubeconfig_minify(cfg)?))?
```

`FileSystem` is a Blood service. Functions that read files name it in `needs` instead of taking a parameter, so run them inside `provide { std.sys.Host, k8c.FileSystem.Os } { .. }`.

## Notes for Blood programs

- `k8c.Native` is the client's C code. A program provides it and sets `allow_ffi: true` on `k8c` and `k8c_typed`, as the commands above do. If it wraps the client in a layer of its own, it also needs `ffi: Ffi {}` in `package.blood`.
- An informer returns what each handler is due from `poll`, since a Blood closure cannot be stored.
- A forked task cannot use the live environment, which every request reads. Put `provide { std.sys.Env.Snapshot } { .. }` inside the outer `provide`, and give each task a clone of the client.

## kubectl

Call `k8c.run_kubectl` (also provide `k8c.spdy.Native` and `std.tasks.PoolTasks`), or clone `https://github.com/wallyqs/k8c.blood` at `v0.1.0` and run `blood build k8c_kubectl.main -o k8c-kubectl` there. Follows [kubectl at 30b3ecddc9bb](https://github.com/kubernetes/kubectl/commit/30b3ecddc9bbf43edf608ffc9c247da875278712). Run `k8c-kubectl help` to list commands and `k8c-kubectl COMMAND --help` for options.

```sh
# Offline manifests and kustomize
k8c-kubectl version --client
k8c-kubectl create deploy demo --image=web:1 --dry-run=client -oyaml
k8c-kubectl kustomize ./overlay

# Query, watch, and wait
k8c-kubectl api-resources -owide
k8c-kubectl get pods -A --sort-by=.metadata.name
k8c-kubectl wait --for=condition=Ready pod/web --timeout=30s

# Remote exec and TCP port forwarding (localhost by default)
k8c-kubectl exec pod/web -- date
k8c-kubectl port-forward pod/web 8080:80
k8c-kubectl port-forward service/web :http

# Verbose HTTP tracing (stderr) and profiling
k8c-kubectl get pods --watch -v=6 --log-flush-frequency=1s
k8c-kubectl get pods -v=9
k8c-kubectl get pods --profile=cpu --profile-output=/tmp/cpu.pprof

# Shell completion (registers `kubectl`) and plugins
k8c-kubectl completion bash
k8c-kubectl plugin list
```

- `exec`, `attach`, `cp`, and interactive `run`/`debug` require WebSocket v5 (`cp` needs `tar` in the container).
- `port-forward` negotiates SPDY over WebSocket with direct SPDY fallback via the bundled [spdy.dev 0.1.0 runtime](https://github.com/wallyqs/spdy.dev/commit/e12fe4db9531c2b273495e08479ae0a43dd2ed6d).
- `-v=9` logs masked headers, a curl command, and timings without payloads; review logs before sharing.
- `proxy` and `port-forward` expose your credentials to callers; keep listeners on localhost or a private Unix socket.
- Plugins, completions, `edit`, and `diff` run programs from `PATH`; use a trusted `PATH` and preview mutations with `--dry-run=client` or `--dry-run=server`.

## Features

- **Typed API**: 164 resources across 23 API groups (56 group versions), 2190 generated models, and 148 server-side apply builders
- **Config & auth**: YAML 1.1 kubeconfig load/merge/validate/minify/flatten/redact, in-cluster config, rotating token files, mTLS, impersonation, and cached exec plugins
- **REST transport**: TLS/mTLS, same-server redirects, warning headers, Kubernetes `Status` errors, throttling, and retries
- **Dynamic & discovery**: unstructured clients, API discovery, REST mapping, paged lists, and conflict retries
- **Watches & informers**: streaming responses, bookmark recovery, shared informers with per-handler resync, filtered events, and local listers
- **Controllers**: typed work queues with per-key rate limiting, Lease-based leader election, LeaseCandidate publication and renewal (`coordination.k8s.io/v1beta1`)

## Public functions

Every public function in the namespace `k8c`:

<details>
<summary>All 122 public functions</summary>

- **Kubeconfig**: `kubeconfig_decode`, `kubeconfig_parse`, `kubeconfig_encode`, `kubeconfig_write`, `kubeconfig_write_to_file`, `kubeconfig_resolve_paths`, `kubeconfig_relativize_paths`, `kubeconfig_minify`, `kubeconfig_shorten`, `kubeconfig_redact`, `kubeconfig_flatten`, `kubeconfig_load`, `kubeconfig_default_filename`, `kubeconfig_loading_rules`
- **Config validation**: `is_config_empty`, `kubeconfig_validate`, `kubeconfig_confirm_usable`
- **REST config and overrides**: `parse_timeout`, `rest_config`, `client_namespace`, `merged_raw_config`
- **Authentication and exec plugins**: `validate_plugin_policy`, `exec_credential_request`, `exec_credential_decode`, `exec_credential_expired`, `exec_credential_error`, `auth_headers`, `load_exec_credential`, `load_exec_credential_from_env`
- **Clientcmd and in-cluster config**: `in_cluster_config`, `is_empty_config_error`, `is_context_not_found`, `is_configuration_invalid`, `empty_config_error`, `missing_config_message`, `deferred_raw_config`, `deferred_client_config`, `deferred_namespace`, `build_config_from_flags`, `build_config_from_getter`, `default_path_options`, `path_options_view`, `loading_rules_starting_config`, `path_options_starting_config`, `remove_namespaces_prefix`, `auth_info_load`, `auth_info_complete`, `auth_info_merge_config`, `modify_config`, `new_kubeconfig_part`
- **REST requests**: `path_segment_errors`, `default_versioned_api_path`, `default_server_url`, `server_url_for`, `kubernetes_user_agent`, `rest_request`
- **Responses, warnings and retries**: `rest_retry`, `rest_warnings`, `rest_result`
- **Client transport and state**: `copy_client_config`, `load_tls_files`, `client_tls`, `cached_file_token`, `url_backoff`, `client_headers`, `redirect_chain`, `client_do`, `client_raw`, `client_stream`, `client_throttle`, `rest_client_info`
- **Kubernetes API objects and apply**: `api_object`, `apply_configuration`, `apply_fields`, `api_time`, `api_quantity`
- **Typed request execution**: `event_selector`, `typed_request`, `typed_do`
- **Dynamic resources, paging and conflict retry**: `dynamic_request`, `dynamic_do`, `dynamic_pages`, `conflict_defaults`, `retry_on_conflict`
- **API discovery and REST mapping**: `discovery_media`, `split_discovery`, `preferred_resources`, `rest_mapping`, `discovery_request`, `discovery_get`, `discover`
- **Streaming watches and bookmark recovery**: `watch_events`, `watch_stream`
- **Informer stores, indexes and listers**: `cache_key`, `split_cache_key`, `cache_store`, `filter_events`, `informer_update`, `informer_schedule`
- **Reflector list/watch snapshots**: `reflector_read`
- **Rate-limited work queues**: `queue_limiter`, `work_queue`
- **Leader election and Lease records**: `lease_lock`, `lease_record`, `lease_spec`, `leader_config`, `leader_election`
- **Coordinated LeaseCandidate publication**: `candidate_config`, `candidate_controller`
- **YAML**: `yaml_parse`, `yaml_text`
- **URLs**: `url_resolve`, `url_parse`
- **Paths**: `path_clean`, `path_dir`, `path_join`, `path_rel`, `path_resolve`, `path_make_abs`
- **kubectl argument parsing**: `kubectl_parse`
- **kubectl**: `kubectl_run`, `kubectl_run_client`

</details>

## Acknowledgements

k8c's behavior is derived from [client-go](https://github.com/kubernetes/client-go) and [kubectl](https://github.com/kubernetes/kubectl), the work of the Kubernetes Authors and community. See `NOTICE` and `LICENSES/` for the full notices.

k8c is an independent project and is not affiliated with or endorsed by the Kubernetes project.
