**Project**

Repository: https://github.com/facebookresearch/segment-anything.git

Exact commit: dca509fe793f601edb92606367a655c15ac00fdf

Inference task: Image segmentation (automatic mask generation)

**Repo map**

Environment: setup.py (SAM has no pyproject.toml or requirements.txt), Python 3.13.14, torch 2.16.0, torchvision 0.29.2

Entry point: scripts/amg.py

Model: checkpoints/sam_vit_h_4b8939.pth (ViT-H, 2.4 GB, downloaded in the setup below)

Input: notebooks/images/truck.jpg (included in the SAM repository; same as `evidence/input.jpg`)

Output: output/truck/ (one PNG per mask, plus metadata.csv; one example is `evidence/output.png`)

**Environment setup**
```text
git clone https://github.com/facebookresearch/segment-anything.git
cd segment-anything
git checkout dca509fe793f601edb92606367a655c15ac00fdf
uv venv --python 3.13.14
source .venv/bin/activate
uv pip install torch==2.16.0 torchvision==0.29.2
uv pip install opencv-python pycocotools matplotlib onnxruntime onnx jupyter
uv pip install -e .
mkdir -p checkpoints
wget -P checkpoints https://dl.fbaipublicfiles.com/segment_anything/sam_vit_h_4b8939.pth
```

**Inference** 

Run this command inside the `segment-anything` folder, with the virtual environment activated:

```text
python scripts/amg.py --checkpoint checkpoints/sam_vit_h_4b8939.pth --model-type vit_h --input notebooks/images/truck.jpg --output output
```

The terminal prints `Done!` when it finishes. Open the masks in `output/truck/` and compare them with `evidence/output.png`.

To run it again, delete `output/truck/` first, because the script stops if this folder already exists.

**One real failure**

Category: FileNotFoundError

Root cause: My checkpoint and my input picture were not in the folders used in the command, so the script could not find them.


Minimal fix: I created a folder called `checkpoints` and put the model in it, and I put the picture in the folder given in `--input`.

**AI agent check**

Which AI coding agent did you use?: Copilot. I also used Claude to check and revise this README.

What did it change?: Copilot wrote a test file for me, but it did not really work. Claude corrected the repository details and commands in this README.

How did you verify the change?: I found that I did not need the test file, because the repository already provides `scripts/amg.py`. 

I followed the setup commands above in a new clone, ran `scripts/amg.py` myself, and opened the output masks to check that they matched the input image.
