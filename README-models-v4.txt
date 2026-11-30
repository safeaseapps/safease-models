Safease models — release "models-v4" (Nov 30, 2026)
====================================================

depth_anything_v2_small.tflite   49,332,028 bytes
SHA-256  dc54dc2752d23169a77558085cf046993e59d083902ea83116d65ae76d440eea

What:   Depth Anything V2 — Small (ViT-S), monocular depth (camera "3D photo").
Licence: Apache License 2.0. ONLY the Small model is Apache-2.0
         (Base / Large / Giant are CC-BY-NC-4.0 and must not be used).
Source: https://github.com/DepthAnything/Depth-Anything-V2  (Yang et al. 2024)
        ONNX export: https://github.com/fabio-sim/Depth-Anything-ONNX
        release v2.0.0, depth_anything_v2_vits_dynamic.onnx
        (SHA-256 46c4e8eeda3a27f34701831b6a2ec7753d7b38779b215acb5633424703deed8f)
How it was made (reproducible):
  1. input fixed to 1 x 3 x 518 x 392 (portrait), onnxsim
  2. onnx2tf 2.6.9, TensorFlow 2.20:  -tb tf_converter -rtpo Erf
     (Erf replaced so no "Flex" ops are needed), float16 weights
  3. checked against the ONNX model on a real photo: correlation 0.99999
Input:  [1, 518, 392, 3] float32, RGB / 255, ImageNet mean/std normalised
Output: [1, 518, 392] float32 relative depth (bigger = nearer)

Upload THIS file unchanged to a new release "models-v4" in
github.com/safeaseapps/safease-models (the app checks the SHA-256 above;
a different file is refused). Never delete the release afterwards.
