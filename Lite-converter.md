```
tflite_convert \
  --output_file=converted_model.tflite \
  --graph_def_file=original_model.pb \
  --input_arrays=Mul \
  --output_arrays=final_result
```
[More details](https://www.tensorflow.org/lite/convert/cmdline_examples)