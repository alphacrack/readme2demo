# Headless browsers in the verification sandbox

**Go for the screenshot and Playwright quickstart in [#243](https://github.com/alphacrack/readme2demo/issues/243).**
Pin the Playwright image and npm package to the same release. The unmodified
`mcr.microsoft.com/playwright:latest` command failed before Chromium started.
That image identified itself as `v1.46.1-jammy`, while npm installed Playwright
1.66.0 and looked for the absent `chromium_headless_shell-1259`.

Tested on 2026-12-17 with Docker Engine 29.3.0, Linux x86_64 (WSL2), cgroup v2,
and `mcr.microsoft.com/playwright:v1.66.0-noble` (manifest
`sha256:34fd38488e4367bb217f88795119f8f07eb2822ee8684d7f24d3430945319bbe`).

| Constraint | Observed result |
| --- | --- |
| Container boundary | The container reported zero effective and bounding capabilities, `NoNewPrivs: 1`, 4 GiB memory, two CPUs and 512 tasks. The image ran as UID 0. |
| Shared memory | A single page produced a 1280×720 PNG with Docker's default 64 MiB `/dev/shm`. The same fixture passed with Playwright's `--disable-dev-shm-usage` default removed via `ignoreDefaultArgs`. Neither an increased shm allocation nor the disk fallback was required for this page. |
| PID limit | A single local page peaked at 94 tasks in the 512-limit run. In three fresh containers per limit, 81–87 tasks never passed, 88 and 89 passed once each, 90 passed twice, and 91 passed three times. One run at 94 also exceeded the 42-second probe timeout. These are workload-specific observations. Keep the existing 512 limit for concurrent or larger workloads. |
| Browser sandbox | Playwright's default Chromium launch worked. With `chromiumSandbox: true`, the same image emitted `Running as root without --no-sandbox is not supported. See https://crbug.com/638180.` This establishes the requirement for this image's root user. |
| Quickstart | All six generated example tests passed with one CI worker (8.4 seconds, 6.8 seconds on repeat), two tests each in Chromium, Firefox and WebKit. The generated tests use the public Playwright site. |

## Reproduce

From a Bash shell with Docker and network access to npm and the public test
pages, run each gate in a fresh container:

```bash
image=mcr.microsoft.com/playwright:v1.66.0-noble
limits=(--rm --cap-drop ALL --security-opt no-new-privileges:true
        --memory 4g --cpus 2 --pids-limit 512 --network bridge -w /work)

docker run "${limits[@]}" "$image" sh -ec '
  npx --yes playwright@1.66.0 screenshot --browser chromium https://example.com /tmp/out.png
  od -An -tx1 -N8 /tmp/out.png'

docker run "${limits[@]}" "$image" sh -ec '
  CI=1 npm init playwright@1.17.139 --yes -- --quiet --lang=js --no-browsers
  CI=1 npx playwright test --reporter=line'
```

The first command prints the PNG signature `89 50 4e 47 0d 0a 1a 0a`. The
quickstart used `create-playwright` 1.17.139 and generated tests for Playwright
1.66.0. Check the generated dependency version when repeating the quickstart.
`--no-browsers` reuses the browsers shipped in the image.

For the PID sweep, only `--pids-limit` changed. Each container ran one Node
process using `playwright-core` 1.66.0, opened one Chromium page containing a
heading and a paragraph from a read-only local fixture, checked the screenshot's
PNG signature, closed the browser, and read `/sys/fs/cgroup/pids.peak`.
This measures a single screenshot. The full readme2demo pipeline and pages
under sustained renderer or shared-memory pressure remain untested.
