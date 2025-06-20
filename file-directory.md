```
/home/hwayeon/
├── .../
│   ├── Projects/
│   │   └── .../
│   │       ├── data/
│   │       ├── pipelines/
│   │       │   └── .../
│   │       │   └── .../
│   │       │   └── .../
│   │       │       ├── data
│   │       │       ├── src/data_processing
│   │       │       │   ├── ....py
│   │       │       │   ├── ....py
│   │       │       │   └── ...
│   │       │       └── params.yaml
|
├── .../
│   └── Data/
│       ├── .../
│       ├── .../
│       ├── .../
│       ├── .../
│           └── .../
│               └── .../
│                   └── .../
│                       ├── .../
│                       │   └── .../
│                       │       └── .../
│                       │           └── ..._image_00000.jpg
│                       ├── annotations.json
│                       └── ...
└── Libraries/
    └── utils/
        └── misc/
            └── ...
```

```
syntheticImages/
├── data/
│   └── synthetic_backgrounds/
│       ├── background_1.png
│       ├── background_1.csv
│       └── ...
├── src/
│   ├── data_processing/
│   │   ├── P01_slice_images.py
│   │   ├── P04_synthesise_slice_images.py
│   │   ├── background_generator.py        # patch_based_synthesis()
│   │   └── generate_synthetic_backgrounds.py
│   └── tools/
│       └── output_colour_matrix.py
│       ├── 7833_Excel_Image.xlsm
│       ├── BackgroundTemplate.csv        # 7833_Excel_Image.xlsm, exported in csv format
└── params.yaml

```