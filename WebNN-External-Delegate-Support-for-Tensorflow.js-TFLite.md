## Introduction

This is a new TensorFlow Lite external [Delegate](https://www.tensorflow.org/lite/performance/delegates) based on
[Web Neural Network API](https://www.w3.org/TR/webnn/) (WebNN), a W3C specification for constructing
and executing computational graphs of neural networks. Under the hood, the WebNN
external delegate C++ implementation is packaged as a standalone WASM module
(Emscripten side module), [dynamically linked](https://emscripten.org/docs/compiling/Dynamic-Linking.html) by the
[`tfjs-tflite`](https://www.npmjs.com/package/@tensorflow/tfjs-tflite) package, that would enable hardware acceleration of
TensorFlow Lite WebAssembly runtime by leveraging on-device accelerators for web browsers.


## Build Infrastructure

We utilize the forked [tflite-support](https://github.com/jinjingforever/tflite-support) repo with the addition of
WebNN delegate implementation patch to build both the WebNN integrated tfjs-tflite and a standalone WebNN external
delegate wasm binary.

This is based on bazel build and all the build details are defined in this [BUILD](https://github.com/huningxin/tflite-support/blob/webnn_delegate_side_module/tensorflow_lite_support/web/tflite_model_runner/cc/BUILD) file.

1) **WebNN integrated tfjs-tflite**: this is an old machanism that integrates delegates into the tfjs-tflite runtime.
It will build 3 targets `tflite_model_runner_wasm`, `tflite_model_runner_wasm_simd`, and `tflite_model_runner_wasm_threaded_simd`
which are defined in the [BUILD](https://github.com/huningxin/tflite-support/blob/webnn_delegate_side_module/tensorflow_lite_support/web/tflite_model_runner/cc/BUILD) file, and finally generate following files:
- tflite_model_runner_cc.js
- tflite_model_runner_cc.wasm
- tflite_model_runner_cc_simd.js
- tflite_model_runner_cc_simd.wasm
- tflite_model_runner_cc_threaded_simd.js
- tflite_model_runner_cc_threaded_simd.wasm
- tflite_model_runner_cc_threaded_simd.worker.js

2) **Standalone WebNN external delegate wasm binary**: this is a new machanism that delegates are all standalone wasm module,
built by Emscripten as a side module, the tfjs-tflite runtime loads these external delegates dynamically. It will build
one target `tflite_webnn_delegate_wasm` and generates a standalone wasm file:
- webnn_external_delegate_wasm.wasm

  Currently we use a pre-build [tfjs-tflite](https://github.com/huningxin/tflite-support/tree/webnn_delegate_side_module/tensorflow_lite_support/web/tflite_model_runner/demo/src/tfjs-tflite)
that supports external delegate (provided by Google) to load the WebNN external delegate.

### Install dependencies
1. Install [bazel-4.2.2](https://docs.bazel.build/versions/main/install.html)
2. Get the code:
```
git clone https://github.com/huningxin/tflite-support
cd tflite-support
git checkout webnn_delegate_side_module
```
3. (Optional) The patch `tensorflow_lite_webnn_delegate.patch` under the `third_party` folder includes the WebNN delegate
implementation. The current version is based on branch [webnn_delegate_side_module](https://github.com/huningxin/tensorflow/tree/webnn_delegate_side_module).
If you have implementation change on WebNN delegate, do following steps to regenerate this patch and then replace it in
the `third_party` folder.
Run command:
```
git clone https://github.com/huningxin/tensorflow
cd tensorflow && git checkout webnn_delegate_side_module
git diff 2fc5642831922c2935bc45597557a811fb1f5189...> tensorflow_lite_webnn_delegate.patch
```

### Build
Goto the `tensorflow_lite_support/web/tflite_model_runner/demo` folder run command:
```
./build.sh
```
It will generate both **WebNN integrated tfjs-tflite** and the one **WebNN external delegate wasm binary**.

### Demo

1. Copy necessary files and start a server for the demo with:
 ```
./start.sh
```
2. Start a Chrome Canary (on Windows) or dev (on Linux), ensure the `experimental web platform features` flag is enabled (to enable WebNN).
3. Navigate to http://127.0.0.1:8080
4. Predict MobileNetv2 with/without Webnn Delegate to see the performance difference. You can try both external delegate and builtin delegate.