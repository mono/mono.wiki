## Releases

Latest recommended build: [mono-wasm.zip](https://jenkins.mono-project.com/job/test-mono-mainline-wasm/466/label=ubuntu-1804-amd64/Azure/processDownloadRequest/466/ubuntu-1804-amd64/sdks/wasm/mono-wasm-f382b069151.zip)

## CI

[master job](https://jenkins.mono-project.com/job/test-mono-mainline-wasm/)

[PR job](https://jenkins.mono-project.com/view/Pull%20requests/job/test-mono-pull-request-wasm/)

CI trigger message: `@monojenkins build wasm`

## Build instructions

Follow the instructions found in [Readme](https://github.com/mono/mono/blob/master/sdks/wasm/README.md)

## Debugger

Debugging can be done by following the crude instructions in the mono-wasm.zip README plus using the ws-proxy from this commit:  https://github.com/kumpera/ws-proxy/commit/66d6743359c55a6a56416e1b610b4cfc380380b7

