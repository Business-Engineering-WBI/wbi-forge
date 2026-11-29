# wbi-forge

`cmake -DCMAKE_BUILD_TYPE=Release ..`

`cmake --build . --config Release`

```bash
pip install torch torchvision torchaudio --upgrade --force-reinstall --index-url https://download.pytorch.org/whl/cu130
```
```bash
pip install torch>=1.13.0+cu116 torchvision>=0.13.0+cu116 torchaudio>=0.13.0 --extra-index-url https://download.pytorch.org/whl/cu116
```
```bash
pip install torch torchvision.venv/lib/python3.14/site-packages --index-url https://download.pytorch.org/whl/cu132
```

# Build

## Build in release mode:

```bash
cmake --preset linux-ninja-gcc-x64 \\
      -B build/linux-ninja-gcc-x64-release \\
      -DCMAKE_BUILD_TYPE=Release \\
      -DSANITIZE=OFF
cmake --build build/linux-ninja-gcc-x64-release -j$(nproc)\
```

Run from project folder with working dir as project dir root
```bash
./build/linux-ninja-gcc-x64-release/App/App
```