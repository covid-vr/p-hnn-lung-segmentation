# P-HNN Segmentation

We add a zip with a modified code into our [environment](https://github.com/covid-vr/covid-vr-docker). To have access to the original project request it [here](https://adampharrison.gitlab.io/p-hnn/).

> You need to execute the [covid-vr-env](https://github.com/covid-vr/covid-vr-docker) to prepare the environment.

```
{PYTHON_PATH} {PHNN_EXECUTABLE_PATH} --nii_path {nii_path} --directory_out {output_path} --batch_size {batch_size} --threshold {threshold}
```


For test you can use in NII_PATH of camera-shot-generator project
The default values for our pipeline are:
- `PYTHON_PATH='/opt/conda/envs/covid-vr/bin/python'`
- `PHNN_EXECUTABLE_PATH='/opt/p-hnn-lung-segmentation/segment_lung_phnn.py'`
- `BASE_SEGMENTED_OUTPUT_DIR='/data/nii-segmented'`
- `PHNN_THRESHOLD=0.75`, threshold to be considered lung
- `PHNN_BATCH_SIZE=10`