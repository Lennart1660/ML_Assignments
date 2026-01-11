README.md
# Assignment 1

# Project structure
├── assignment_1_example_skeleton/ # Main project directory
│ ├── assets/ # Supplementary files
│ │ └── assignment_1_example.md # Assignment instructions
│ ├── ml_core.egg-info/ # Python package metadata (ignored)
│ │ ├── dependency_links.txt
│ │ ├── PKG-INFO
│ │ ├── requires.txt
│ │ ├── SOURCES.txt
│ │ └── top_level.txt
│ └── ... # Other project files
├── venv/ # Virtual environment (ignored)
│ ├── Include/
│ ├── Lib/
│ ├── Scripts/
│ ├── share/
│ └── pyvenv.cfg
├── .gitignore # Git ignore rules
├── pyproject.toml # Python project configuration
└── README.md # This file

# setup
- clone the repository
- create a vritual environment using the command : python -m venv venv
- activate it using: venv\Scripts\activate
- then do: pip install -e .