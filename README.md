# Weather Radar Data Visualization Using WMS with Frame Interpolation

A Python-based weather radar visualization project that retrieves **NEXRAD radar reflectivity data through a Web Map Service (WMS)**, visualizes the data geographically, generates a time-based radar animation, and improves the smoothness of the resulting video using **optical-flow-based frame interpolation**.

## Project Overview

Weather radar data is commonly available at discrete time intervals. When these frames are directly converted into a video, the animation can appear jumpy because there are only a limited number of real observations.

This project addresses that problem by:

1. Fetching radar data from a WMS server.
2. Generating radar visualization frames at fixed time intervals.
3. Mapping the radar data using Cartopy.
4. Creating a video from the original radar frames.
5. Calculating optical flow between consecutive frames.
6. Generating intermediate frames using Farneback optical flow.
7. Creating a smoother, higher-frame-rate radar animation.

## Features

* Real-time/historical NEXRAD radar data retrieval through WMS
* Geographic visualization using Cartopy
* Radar reflectivity visualization
* Automatic timestamp generation
* 6-hour radar visualization window
* Key frames generated every 30 minutes
* Optical-flow-based frame interpolation
* Farneback optical flow using OpenCV
* Original and interpolated video generation
* Video preview directly inside Google Colab
* Error handling for WMS frame retrieval

## Workflow

```text
WMS Radar Server
       ↓
Fetch NEXRAD Radar Data
       ↓
Generate Key Frames
       ↓
Geographic Visualization
       ↓
Calculate Optical Flow
       ↓
Generate Interpolated Frames
       ↓
Create Video
       ↓
Compare Original vs Interpolated Animation
```

## Data Source

The project uses the **Iowa Environmental Mesonet NEXRAD WMS service**:

```text
https://mesonet.agron.iastate.edu/cgi-bin/wms/nexrad/n0r.cgi
```

The configured radar layer is:

```text
nexrad-n0r-900913
```

The visualization covers the USA using the following bounding box:

```text
(-130, 20, -60, 55)
```

with coordinate reference system:

```text
EPSG:4326
```

## Technologies Used

* **Python**
* **OWSLib** — WMS communication
* **NumPy** — numerical processing
* **Matplotlib** — visualization
* **Cartopy** — geographic mapping
* **Pillow** — image processing
* **OpenCV** — optical flow and frame interpolation
* **ImageIO** — video generation
* **Google Colab / Jupyter Notebook**

## Installation

Install the required Python packages:

```bash
pip install owslib imageio matplotlib cartopy numpy pillow opencv-python
```

## Configuration

The main configuration parameters are:

```python
WMS_URL = "https://mesonet.agron.iastate.edu/cgi-bin/wms/nexrad/n0r.cgi"

LAYERS = ["nexrad-n0r-900913"]

BBOX = (-130, 20, -60, 55)

CRS = "EPSG:4326"

RESOLUTION = (800, 608)

FPS = 10

DURATION_HOURS = 6

FRAME_INTERVAL_MINUTES = 30

INTERPOLATION_FACTOR = 4
```

### Output Files

The project generates two videos:

```text
realtime_geodata.mp4
interpolated_geodata.mp4
```

`realtime_geodata.mp4` contains the original radar key frames, while `interpolated_geodata.mp4` contains additional frames generated using optical flow.

## Frame Generation

The project calculates the number of radar key frames using:

```python
num_key_frames = (DURATION_HOURS * 60) // FRAME_INTERVAL_MINUTES
```

With the default configuration:

* Duration: **6 hours**
* Frame interval: **30 minutes**
* Key frames: **12**
* Interpolation factor: **4**
* Interpolated frames between consecutive key frames: **3**

The WMS server is queried for each timestamp, and the radar image is rendered on a geographic map with coastlines, gridlines, and UTC timestamps.

## Frame Interpolation

The project uses **Farneback optical flow** to estimate motion between consecutive radar frames.

First, frames are converted to grayscale:

```python
gray_frames = [
    cv2.cvtColor(frame, cv2.COLOR_RGBA2GRAY)
    for frame in frames
]
```

Optical flow is then calculated using:

```python
cv2.calcOpticalFlowFarneback()
```

The calculated flow is used to warp the next frame and create intermediate frames between two original radar observations.

This produces smoother transitions compared with simply displaying the original frames sequentially.

## Video Generation

The generated frames are converted from RGBA to RGB and written to MP4 using ImageIO:

```python
rgb_frames = [frame[..., :3] for frame in frames]

imageio.mimsave(
    output_file,
    rgb_frames,
    fps=fps
)
```

The project creates:

```text
Original Radar Video
        ↓
realtime_geodata.mp4

Interpolated Radar Video
        ↓
interpolated_geodata.mp4
```

## Project Structure

```text
Weather-Radar-Data-Visualization/
│
├── Weather Radar Data Visualization Using WMS.ipynb
├── realtime_geodata.mp4
├── interpolated_geodata.mp4
└── README.md
```

## Main Functions

### `get_map_frame()`

Retrieves a radar image from the WMS server for a specified timestamp.

### `generate_key_frames()`

Generates radar visualization frames over the configured time period.

### `interpolate_frames()`

Uses Farneback optical flow to generate intermediate frames between consecutive radar frames.

### `visualize_frames()`

Displays generated frames in a grid with timestamps.

### `create_video()`

Converts a sequence of frames into an MP4 video.

### `display_video()`

Embeds and displays the generated MP4 video inside Google Colab.

## Results

The project produces two visualizations:

### Original Radar Animation

Uses only the radar key frames retrieved from the WMS service.

### Interpolated Radar Animation

Uses optical flow to generate intermediate frames, producing a smoother animation with a higher frame rate.

The configured pipeline uses approximately:

```text
Original video FPS:       2.5
Interpolated video FPS:   10
Interpolation factor:     4
```

## Applications

This approach can be useful for:

* Weather radar visualization
* Storm movement analysis
* Meteorological data visualization
* Weather animation generation
* Spatiotemporal data visualization
* Radar-based forecasting visualization
* Geographic time-series visualization

## Limitations

* WMS availability and response time depend on the external server.
* Optical flow interpolation estimates motion and does not create new actual radar observations.
* Rapidly changing or complex weather patterns may produce interpolation artifacts.
* The current configuration focuses on a fixed USA bounding box and NEXRAD radar layer.
* Internet access is required to retrieve WMS data.

## Future Improvements

* Add support for multiple radar layers.
* Add interactive geographic controls.
* Implement more advanced optical-flow algorithms.
* Add automatic storm tracking.
* Support larger geographic regions.
* Add precipitation intensity analysis.
* Generate live streaming radar animations.
* Add configurable time ranges and locations.
* Compare different interpolation techniques.

## How to Run

Open the notebook in **Google Colab** or Jupyter Notebook and execute the cells sequentially:

```text
1. Install dependencies
2. Import libraries
3. Configure WMS
4. Fetch radar frames
5. Generate key frames
6. Perform optical-flow interpolation
7. Visualize frames
8. Generate videos
9. Display the videos
```

## Author

**Ashutosh Kumar Jaiswal**

GitHub:
https://github.com/Ashujais

## License

No license is currently specified for this project.
