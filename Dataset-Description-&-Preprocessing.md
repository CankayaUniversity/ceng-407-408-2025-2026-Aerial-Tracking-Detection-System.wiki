# Dataset Description & Preprocessing

## Dataset Description

DataDescription-AntiUAV Dataset

### **1\. Document Purpose**

This Data Description Document provides a complete overview of the Anti-UAV dataset, including its structure, file contents, data formats, and usage considerations.


### **2\. Dataset Title**

Anti-UAV Dataset (Versions: Anti-UAV300, Anti-UAV410, Anti-UAV600)

Created by Institute of North Electronic Equipment, Beijing, China.

### **3\. Dataset Overview**

To advance research in this direction, the Institute of North Electronic Equipment (INEE), Beijing, China, has developed the **Anti-UAV dataset**, a comprehensive benchmark designed specifically for discovering, detecting, recognizing, and tracking UAVs in unconstrained environments. Unlike many existing datasets, this collection is captured entirely in dynamic, real-world scenarios and includes both **RGB** and **infrared (IR)** video sequences. Each video is recorded in **Full HD** and densely annotated with bounding boxes, target attributes, and presence flags for every frame, enabling fine-grained analysis and multi-task model training. The dataset spans a wide range of difficult conditions, including dynamic backgrounds, complex UAV motion patterns, cluttered environments, and tiny-scale targets that are often challenging to perceive even for human observers. This version expands significantly over previous releases, introducing more diverse scenes and multi-scale UAV appearances to better reflect real operational challenges. Notably, while the 410 and 600 versions contain only IR data, the **300-version dataset provides both RGB and IR modalities** and is therefore recommended for building models capable of handling multimodal inputs[1][2][3][4].

**The dataset includes:**

- Full HD video sequences
- RGB videos (Anti-UAV300 only)
- IR videos (all versions)
- Dense frame-level annotations (bounding boxes, attributes, visibility flags)
- Multi-scale UAV targets in complex outdoor scenarios
- Challenging settings such as occlusion, motion blur, small targets, dynamic backgrounds

### **4\. Dataset Versions**

**4.1 Anti-UAV300**

- Contains both RGB and IR videos
- Mainly for multimodal tracking tasks (RGB-T fusion)
- Offers high-quality, densely annotated sequences

**4.2 Anti-UAV410**

- Contains only IR videos
- Provides a thermal infrared benchmark for UAV tracking

**4.3 Anti-UAV600**

- Contains only IR videos
- Expanded dataset with more sequences and scenario diversity
- Hosted primarily on ModelScopes

<img width="980" height="690" alt="resim" src="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/Dataset-sample.png" />

[5]

### **5\. Frame Cut Process**

A simple script was used to split the MP4 videos in the dataset into individual frames. This code goes through all folders in the dataset and finds every .mp4 video file. For each video, it extracts all frames one by one and saves them as JPEG images. The get_all_dir function searches through the directory structure and collects all video paths. Then the video2jpg function opens each video, reads every frame, and saves the frames in a new folder named after the video. In this way, all videos are converted into individual images that can be used later for processing or labeling. 

```python
import os
import cv2


def video2jpg(video_path):
    cap = cv2.VideoCapture(video_path)
    frame_count = 0
    success = True
    print('read video in', video_path)
    videoclass=os.path.basename(video_path).split('.')[0]
    save_jpg_path=os.path.join(os.path.dirname(video_path),videoclass)
    if not os.path.exists(save_jpg_path):
        os.makedirs(save_jpg_path)
        print('make dir {}'.format(save_jpg_path))

    while success:
        success, frame = cap.read()
        if not success:
            break
        params = [cv2.IMWRITE_PNG_COMPRESSION, 1]

        cv2.imwrite(save_jpg_path + "/{}I{}.jpg".format(videoclass,str(frame_count).zfill(4)), frame, params)
        frame_count = frame_count + 1
    cap.release()


def get_all_dir(root_dir):
    video_pathes = []
    for dir in os.listdir(root_dir):
        dir = os.path.join(root_dir, dir)
        if os.path.isdir(dir):
            video_pathes.extend(get_all_dir(dir))
        if dir[-4:] == '.mp4':
            video_pathes.append(dir)
    return video_pathes


root_dir = './dataset'
video_pathes = get_all_dir(root_dir)

for vid, video_path in enumerate(video_pathes):
    video2jpg(video_path)

```
  


### **6\. Script for Organizing Video Frames and Annotations**

This script organizes the Anti-UAV dataset by collecting frames and annotations from each video folder and placing them into a clean directory structure. For every split (train, val, test), it reads the corresponding .json file, checks which frames contain the target, and copies the corresponding images into a unified output folder. If a frame has a valid bounding box, the script normalizes it according to the image resolution and saves it as a text file. Missing images or empty annotations are skipped. This process makes the dataset easier to work with and ready for further processing.

```python
import os
import json
import shutil

# 📏 Fixed image resolution used by the Anti-UAV410 dataset
IMG_WIDTH = 640
IMG_HEIGHT = 512


def organize_dataset(input_base_dir="dataset", output_base_dir="dataset_rgb"):
    """
    Organizes the Anti-UAV dataset by converting per-video frames and annotations
    into a flat directory structure (images/train, labels/train). Execute separately for RGB and IR images with 
    different output_base_dir.

    Each frame is renamed with a <videoFolder>_<frameIndex> pattern while retaining
    visibility information from the 'visible.json' or 'infrared.json' file. Bounding boxes are converted
    to normalized center format. Missing frames or empty annotations are automatically skipped.
    """

    # Dataset splits to process
    splits = ['train', 'val', 'test']

    for split in splits:
        input_dir = os.path.join(input_base_dir, split)
        image_out_dir = os.path.join(output_base_dir, f"images/{split}")
        label_out_dir = os.path.join(output_base_dir, f"labels/{split}")

        # Ensure output directories exist
        os.makedirs(image_out_dir, exist_ok=True)
        os.makedirs(label_out_dir, exist_ok=True)

        print(f"\nStarting: {split.upper()} set")

        # List all video folders under the current split
        video_folders = [f for f in os.listdir(input_dir)
                         if os.path.isdir(os.path.join(input_dir, f))]

        for video_folder in sorted(video_folders):
            video_path = os.path.join(input_dir, video_folder)
            label_path = os.path.join(video_path, "visible.json")

            # Check annotation file existence
            if not os.path.exists(label_path):
                print(f"[!] Missing annotation file: {label_path}")
                continue

            # Load annotation JSON
            with open(label_path, "r") as f:
                label_data = json.load(f)

            exists = label_data.get("exist", [])
            gt_rect = label_data.get("gt_rect", [])
            rect_index = 0  # Tracks which bounding box corresponds to which frame

            print(f"\nProcessing {split}/{video_folder} ({len(exists)} frames)...")

            for i in range(len(exists)):
                # Construct frame paths
                original_jpg = os.path.join(video_path, "visible", f"visibleI{i:04d}.jpg")
                new_basename = f"{video_folder}_{i:04d}"
                new_image_path = os.path.join(image_out_dir, f"{new_basename}.jpg")
                new_label_path = os.path.join(label_out_dir, f"{new_basename}.txt")

                # Skip missing images
                if not os.path.exists(original_jpg):
                    print(f"Missing image: {original_jpg}")
                    continue

                # Copy .jpg file to the unified output directory
                shutil.copy(original_jpg, new_image_path)

                # If the object exists in this frame → create annotation
                if exists[i] == 1:

                    # Validate bounding box availability
                    if rect_index < len(gt_rect) and gt_rect[rect_index]:
                        try:
                            x, y, w, h = gt_rect[rect_index]
                            rect_index += 1
                        except ValueError:
                            # Bounding box is empty, malformed, or None
                            print(f"Empty bbox at frame {i}, skipping.")
                            continue
                    else:
                        # No bounding box for this frame
                        print(f"No bbox for frame {i}, skipping.")
                        continue

                    # Convert bounding box to (cx, cy, w, h) format
                    cx = (x + w / 2) / IMG_WIDTH
                    cy = (y + h / 2) / IMG_HEIGHT
                    nw = w / IMG_WIDTH
                    nh = h / IMG_HEIGHT

                    # Write label file (class = 0 -> drone)
                    with open(new_label_path, "w") as lf:
                        lf.write(f"0 {cx:.6f} {cy:.6f} {nw:.6f} {nh:.6f}\n")

            print(f"Finished: {split}/{video_folder}")

        print(f"\nCompleted {split.upper()} set.")

    print("\n All dataset splits processed successfully.")


organize_dataset()
```

### **7\. File Descriptions**

7.1 Image Frames (RGB & IR)

| **Field** | **Description** |
| --- | --- |
| Format | .jpg / .png |
| Resolution | 640x512 |
| Modalities | RGB (300), IR (300/410/600) |
| Naming | Sequential: visible0000.jpg, infrared0001.jpg |

**Notes and Considerations**

- IR videos use thermal contrast, especially helpful at night.
- UAVs may be extremely small, sometimes <1% of image area.

**7.2 Annotation Files**

Each video is accompanied by a JSON file containing frame-level annotations, typically formatted as:

**frame_id, x,y, width,height, exists_flag, gt_rect, scenario variations**

Additionally, each video in the training, validation, and test sets includes a separate JSON file that specifies the difficulty level or scenario type of the video.

**Term Meanings**

| **Label** | Explanation |
| --- | --- |
| frame_id | Frame index starting from 0 |
| **x, y** | Top-left coordinates of bounding box |
| **width, height** | Size of bounding box |
| **existing_flag** | 1 = target exists and visible, 0 = not visible |
| **gt_rect** | ground truth rectangle position of uav |
| **scenario variations** | Thermal Crossover', 'Out-of-View', 'Scale Variation', 'Fast Motion', 'Occlusion', 'Dynamic Background Clutter', 'Tiny Size', 'Small Size', 'Medium Size', 'Normal Size', 'Low Illumination' |

# References

Recommended citations include:

[1]Jiang et al., Anti-UAV: A Large-Scale Benchmark (T-MM 2021)

[2]Huang et al., Anti-UAV410: Thermal Infrared Benchmark (T-PAMI 2023)

[3]Zhu et al., Evidential Detection and Tracking Collaboration (2023)

[4]Zhao et al., Anti-UAV Challenges (2020-2025)

[5]Official Repository for Anti-UAV GitHub repository. Available: https://github.com/ZhaoJ9014/Anti-UAV?tab=readme-ov-file



