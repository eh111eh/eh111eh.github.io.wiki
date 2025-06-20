/home/will/
├── Dyneval/
│   ├── Projects/
│   │   └── Morphology/
│   │       ├── data/
│   │       │   └── checkpoints/
│   │       ├── pipelines/
│   │       │   └── detector/
│   │       │       ├── P04/
│   │       │       │   ├── __init__.py
│   │       │       │   ├── run_p04.py        ◀── Your main script (with __main__)
│   │       │       │   └── ...               ◀── Additional scripts if needed
│   │       │       └── ...
│   │       └── params.yaml                   ◀── Global + pipeline parameters
│   └── ...
├── Dyneval/
│   └── Data/
│       ├── DS_VM_01/
│       ├── DS_VM_synthetic_01/
│       ├── DS_VM_synthetic_02/
│       ├── DS_VM_synthetic_04/
│       └── DS_VM_synthetic_05/              ◀── Auto-generated next folder
│           └── interim/
│               └── images/
│                   └── 512x512/
│                       ├── 0001/
│                       │   └── scene_001/
│                       │       └── 10X/
│                       │           └── synthetic_image_00000.jpg
│                       ├── annotations.json
│                       └── ...
└── Libraries/
    └── utils/
        └── misc/
            └── format_params.py             ◀── Your format_params() function
