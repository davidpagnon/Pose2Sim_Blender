# Visit the website!

Please visit the website! (after leaving a **⭐star⭐**! 😇)

[https://davidpagnon.github.io/Pose2Sim_Blender](https://davidpagnon.github.io/Pose2Sim_Blender)


<br>

---

<br>

<!-- Add JOSS when available -->
[![License](https://img.shields.io/badge/license-MIT-blue)](https://opensource.org/license/mit)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.10658948.svg)](https://zenodo.org/doi/10.5281/zenodo.10658947)
[![Stars](https://img.shields.io/github/stars/perfanalytics/pose2sim)](https://github.com/perfanalytics/pose2sim/stargazers)
\
[![Discord](https://img.shields.io/discord/1183750225471492206?logo=Discord&label=Discord%20community)](https://discord.com/invite/4mXUdSFjmt)
[![Sponsor](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=%23fe8e86)](https://github.com/sponsors/davidpagnon)
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/davidpagnon/Pose2Sim_Blender)


# Pose2Sim Blender

https://github.com/user-attachments/assets/3fc10178-c1f6-4067-adc1-1d67c447160f

**`Pose2Sim_Blender` is a Blender add-on for visualizing [Pose2Sim](https://github.com/perfanalytics/pose2sim) results and rigging your character with markerless kinematics.**

It can be used to visualize:

- Camera positions, orientations, field of view, etc. (using a `.toml` calibration file)
- Videos, image sequences, or still images in the camera frame of reference
- Markers trajectories (from `.trc` or `.c3d` files)
- Skeletal OpenSim data (`.osim` models, `.mot` motions, and `.mot` forces)
- And much more...

<!-- <img src='Content/Demo_Sim2Blend.gif' title='Pose2Sim_Blender demonstration. An OpenSim model imported in Blender, along with its motion, markers, and force results. Cameras and associated videos are also visualized.'  width="760"> -->


> [!NOTE]
>
> - [Pose2Sim](https://github.com/perfanalytics/pose2sim) is an open-source pipeline for obtaining research-grade 3D motion analysis from consumer-grade cameras (**such as phones, webcams, GoPros, etc**). Its main application fields are sports science, biomechanics, and animation. 
> - [OpenSim](https://simtk.org/projects/opensim) is an open-source software for research in biomechanics, widely used in motion capture (MoCap).
> - [Blender](https://www.blender.org) is an open-source software used for 3D modeling, animation, and rendering.

<br>

> [!IMPORTANT]
> This project is completely free and open-source: it you like it and find it useful, please consider supporting it!\
> You can help make it more visible and sustainable by ⭐ [Giving us a star](https://github.com/davidpagnon/pose2sim_blender) ⭐ or ❤️ [Becoming a sponsor](https://github.com/sponsors/davidpagnon). ❤️

> [!IMPORTANT]
> If you want to contribute to Sports2D or Pose2Sim, please see [How to contribute](#how-to-contribute-and-to-do-list) or join the Discord community! [![Discord](https://img.shields.io/discord/1183750225471492206?logo=Discord&label=Discord%20community)](https://discord.com/invite/4mXUdSFjmt)

<br>

# Contents
1. [Installation](#installation)
2. [Demonstration](#demonstration)
    1. [Camera tools](#camera-tools)
    2. [OpenSim imports](#opensim-imports)
    3. [Other tools](#other-tools)
4. [How to cite and how to contribute](#how-to-cite-and-how-to-contribute)

<br>

# Installation

> [!NOTE]
> For Blender < 4.4, see the old and tricky installation procedure [here](https://github.com/davidpagnon/Pose2Sim_Blender/tree/099dce48c7734bbfc0d6f7d1cb4699d4ca1e0623#installation). I'd strongly suggest updating your Blender version instead.

https://github.com/user-attachments/assets/e976935f-e427-4040-83d5-b9bc9fcf7602

<br>

- **Install Blender:**\
  Download and install [Blender](https://www.blender.org/download/) 

- **Download the Pose2Sim_Blender add-on:**\
  Download [Pose2Sim_Blender.zip](https://github.com/davidpagnon/Pose2Sim_Blender/raw/main/Pose2Sim_Blender.zip)

- **Install the add-on in Blender**

  - Open Blender -> Edit -> Preferences -> Add-ons -> Down arrow to the upper-right corner -> Install from Disk... -> Choose Pose2Sim_Blender.zip\
  - Check `Pose2Sim Blender` to enable it
  - Press `n` or Click on the tiny arrow on the upper-right corner of the 3D viewport to open the tool
    ![Install and enable the Pose2Sim_Blender add-on](Content/Addon_install.png)
    ![Enable an add-on from disk](Content/Addon_enable.png)
    ![Where to find Pose2Sim add-on](Content/Show_Pose2Sim_addon.png)

> [!WARNING]
> It might take a few minutes to install, as all the required dependencies will be installed in the background.

<br>

# Demonstration

> [!NOTE]
> Find example files in the `Examples` folder of your [Pose2Sim_Blender.zip](https://github.com/davidpagnon/Pose2Sim_Blender/raw/main/Pose2Sim_Blender.zip) archive.

<img src="Content/Pose2Sim_Blender_Demo.png" width="760">

### Camera tools

- **Import:**\
  Import a `.toml` calibration file from Pose2Sim.
- **Export:**\
  Export updated cameras as a `.toml` calibration file.
- **Show:**\
  Import videos, image sequences, or still images in your camera frame of reference.\
  The image plane is automatically scaled when translated.\
  You can optionally chose a frame_offset different from 0.
- **Film:**\
  Render view from all or selected cameras, as a movie or an image sequence.\
  Choose your framerate, the first and last frame to be rendered, and the output quality.

<br>

### OpenSim or Mocap imports

***N.B.:** Make sure you entered the right `Target framerate` (upper right corner).*

- **Markers**:\
  Import a `.trc` or a `.c3d` marker file, e.g., generated by Pose2Sim triangulation.\
  *You can choose the type of skeleton to be created in order to rig your character from the markers (c3d rig not supported yet).*
- **Mocap or IK**:
  - Like in OpenSim, you can import an `.osim` model and a `.mot` motion file to load an animated, biomechanically consistent skeleton.\
  Select both files by holding shift. This also creates an animatable armature that is saved as a `.bvh` file.
  - Alternatively, you can import an `.osim` and a `.bvh` file, or several `.bvh` files at once if you are interested in retargeting characters rather than in biomechanics.

  *You can set a custom Geometry path if needed. `.vtp` files will automatically be converted to `.stl`.*
- **Import Forces**:\
  Import a `.mot` GRF force file.

<br>

### Other tools

- **3D point motion path:**\
  Visualize the motion path of one or several selected 3D points.
- **See through camera:**\
  View from selected camera, with overlaid markers and OpenSim skeletons.
- **Change color:**\
  Change the color of a selected object or collection.
- **Rays from 3D point:**\
  Trace rays from one or several selected 3D points. *This can help you verify if a triangulated point correctly meets 2D keypoints on image planes.*
- **Ray from image point:**\
  ***Coming soon!*** Trace ray from a point selected on an image plane. *This can help you see if rays intersect correctly.* 
- **Export to GLB:**\
  Export to an `.glb` GLB "baked" file, for fast import into other softwares.

<br>



# Cite, Contribute, Validate

### How to cite

If you use Pose2Sim_Blender, please cite [Pagnon et al., 2022b](https://doi.org/10.21105/joss.04362).

     @Article{Pagnon_2022_JOSS, 
      AUTHOR = {Pagnon, David and Domalain, Mathieu and Reveret, Lionel}, 
      TITLE = {Pose2Sim: An open-source Python package for multiview markerless kinematics}, 
      JOURNAL = {Journal of Open Source Software}, 
      YEAR = {2022},
      DOI = {10.21105/joss.04362}, 
      URL = {https://joss.theoj.org/papers/10.21105/joss.04362}
     }

### How to contribute

> [!TIP]
> If you want to contribute to Sports2D or Pose2Sim, please see [this issue](https://github.com/perfanalytics/pose2sim/issues/40) or join the Discord community! [![Discord](https://img.shields.io/discord/1183750225471492206?logo=Discord&label=Discord%20community)](https://discord.com/invite/4mXUdSFjmt)

<br>

*Here is a to-do list. Feel free to complete it:*

- [x] Import data from standard OpenSim data files (.osim, .mot, .trc, grf.mot)
- [x] Import c3d files (borrowed and adapted from [io_anim_c3d](https://github.com/MattiasFredriksson/io_anim_c3d) )
- [x] Save segment position and orientation to .csv files for faster loading of motion next time
- [x] Import multiple persons in the same scene
- [x] Create Example data
- [x] Convert .vtp files to .stl if .stl not found on disk
- [x] Rig from trc markers
- [x] Install OpenSim (for motion .mot files) with a click within the addon (create a venv with the right Python version [cf CEB](https://drive.google.com/file/d/1x3JfKfUXwi-61AqsbDeMVRS_h66Ap-dW/view), install OpenSim and the other dependencies)
- [x] Import cameras from .toml calibration file
- [x] Export cameras to .toml calibration file
- [x] Import images, image sequences, and videos in the camera view
- [x] See through camera and overlay model and markers
- [x] Reproject rays from selected 3D points to image view
- [x] Export to .abc Alembic files
- [x] Viewport render to film with selected cameras
- [x] Write documentation
- [x] Create video tutorial
- [x] Switch from Alembic to GLB export
- [x] Change color of object or collection
- [x] Import .sto motion and force files
- [x] Rig OpenSim model

<br>

- [ ] Trace rays from camera to selected image point
- [ ] Retargetting button (to any other human, animal, or creature mesh)
- [ ] Add IK handles
- [ ] Create new presentation video


### Validation studies

Pose2Sim: Validation studies listed [there](https://perfanalytics.github.io/pose2sim/#validation-studies).

Sports2D: Validations studies listed [there](https://davidpagnon.github.io/Sports2D/#validation-studies).
