# Video to Images Script (run_video2images.py)
## Overview
The script extracts 100 distinct frames from a video optimized for photogrammetry by ensuring minimal overlap and filtering based on the drone's height.

The function subtracts 4 percent from the start and end of the video in order to avoid the takeoff or landing. There are videos that only have a landing or only the takeoff. This does not affect the quality of the saved information.
Frame Selection Logic
The select_100_distinct_frames function handles the frame selection process. It iterates through each frame, estimating the height and filtering out frames below the height threshold. Selected frames are sampled to ensure distinctiveness based on SSIM scores and are saved to the output folder.

#### Command Line Interface (CLI)
The main function sets up a CLI using the argparse library. It allows users to specify the video path, output folder, overlap threshold.

# Images to Model Script (run_images2model.py)
## Workflow Steps
- 00_CameraInit: Initializes the camera for photogrammetry.
- 01_FeatureExtraction: Extracts features from images.
- 02_ImageMatching: Identifies which images should be matched.
- 03_FeatureMatching: Finds correspondences between images.
- 04_StructureFromMotion: Solves for camera positions and intrinsics.
- 05_PrepareDenseScene: Undistorts images.
- 06_CameraConnection: Creates camera connection files.
- 07_DepthMap: Generates depth maps for each image.
- 08_DepthMapFilter: Ensures depth consistency across all depth maps.
- 09_Meshing: Creates the 3D mesh from the depth maps.
- 10_MeshFiltering: Refines the mesh.
- 11_Texturing: Applies texture to the 3D mesh.

# Merging Point Clouds Script (run_merge_clouds.py)
## Script Overview
The script automates the process of reading, processing, scaling, translating, normalizing, and aligning point clouds using CloudCompare.

## Detailed Explanation
Reading Point Clouds: Reads two point clouds from PLY files.

Bounding Box Calculation: Calculates the bounding box sizes of the point clouds.

Scaling Point Clouds: Scales the smaller point cloud to match the size of the larger one.

Translation to Origin: Translates the point clouds to the origin.

Normalization using PCA: Applies PCA to normalize the point clouds.

Initial Alignment: Aligns the point clouds using PCA transformation.

Optional Coloring: Colors the point clouds for visualization.

Writing Point Clouds: Writes the processed point clouds to temporary files.

CloudCompare Alignment and Merging: Uses CloudCompare to fine-tune alignment and merge the point clouds.

#### Command Line Interface (CLI) Explanation
CLI Arguments:

point_cloud_1: Path to the first point cloud file.

point_cloud_2: Path to the second point cloud file.

output_path: Path to the output file where the merged point cloud will be saved.

--color_pc1: Optional argument to specify the color for the first point cloud in R,G,B format.

--color_pc2: Optional argument to specify the color for the second point cloud in R,G,B format.

