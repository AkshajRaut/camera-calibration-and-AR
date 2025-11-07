# Camera Calibration and Augmented Reality System

A real-time augmented reality system that performs camera calibration, pose estimation, and virtual object rendering using computer vision techniques.

![OpenCV](https://img.shields.io/badge/OpenCV-4.x-blue)
![C++](https://img.shields.io/badge/C++-11-green)
![OpenGL](https://img.shields.io/badge/OpenGL-3D-red)
![AR](https://img.shields.io/badge/AR-Enabled-purple)
![License](https://img.shields.io/badge/license-MIT-orange)

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Demo](#demo)
- [Installation](#installation)
- [Usage](#usage)
- [System Pipeline](#system-pipeline)
- [Technical Implementation](#technical-implementation)
- [Camera Calibration](#camera-calibration)
- [Pose Estimation](#pose-estimation)
- [Virtual Object Rendering](#virtual-object-rendering)
- [Feature Detection](#feature-detection)
- [Mathematical Foundations](#mathematical-foundations)
- [Project Structure](#project-structure)
- [Extensions](#extensions)
- [Future Enhancements](#future-enhancements)
- [Troubleshooting](#troubleshooting)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## 🎯 Overview

This project bridges the gap between the physical and digital worlds through camera calibration and augmented reality. The system accurately detects calibration targets (checkerboard patterns or custom objects), determines camera intrinsic parameters, estimates camera pose, and overlays virtual 3D objects that remain correctly aligned as the camera or target moves.

**Key Capabilities:**
- Real-time checkerboard detection and corner extraction
- Camera calibration with lens distortion correction
- 6-DOF camera pose estimation
- Virtual 3D object rendering with accurate perspective
- Robust feature detection using ORB
- Support for custom target tracking (beyond checkerboards)

## ✨ Features

### Core Functionality

#### 1. **Checkerboard Detection & Corner Extraction**
- Automatic detection of internal checkerboard corners
- Sub-pixel accuracy refinement with `cornerSubPix`
- Real-time visualization of detected corners
- Robust handling of lighting variations and perspective distortions

#### 2. **Interactive Calibration Image Selection**
- User-controlled calibration sample collection
- Mapping of 2D image points to 3D world coordinates
- Validation of corner detection before saving
- Visual feedback with highlighted corners

#### 3. **Camera Calibration**
- Computation of intrinsic camera parameters
- Lens distortion coefficient estimation
- Re-projection error calculation
- Calibration data export/import functionality

#### 4. **Real-time Pose Estimation**
- 6-DOF camera position and orientation tracking
- Dynamic rotation and translation vector computation
- Live updates as camera moves
- PnP (Perspective-n-Point) algorithm implementation

#### 5. **3D Point Projection**
- Projection of 3D world points onto 2D image plane
- 3D coordinate axis visualization
- Corner point projection verification
- Perspective-correct rendering

#### 6. **Virtual Object Rendering**
- Custom 3D car model construction
- Real-time AR overlay
- Perspective-accurate rendering
- Dynamic updates with camera movement

#### 7. **Robust Feature Detection**
- ORB (Oriented FAST and Rotated BRIEF) implementation
- Scale and rotation-invariant keypoint extraction
- Real-time feature visualization
- Optimized for AR applications

#### 8. **Custom Target Tracking** (Extension)
- Feature-based tracking on arbitrary targets
- Homography transformation computation
- AR on real-world objects (e.g., membership cards)
- Brute Force Matcher for feature correspondence

## 🎥 Demo

### Augmented Reality Examples

| Stage | Description | Result |
|-------|-------------|--------|
| Detection | Checkerboard corners identified | Sub-pixel accuracy |
| Calibration | Camera parameters computed | < 0.5 pixel error |
| Pose Estimation | Camera position tracked | Real-time 6-DOF |
| AR Rendering | Virtual car overlaid | Perspective-correct |

[**Video Demo Link**](link-to-demo-video) - Full system demonstration showing:
- Calibration process
- Pose estimation with rotation/translation values
- Virtual 3D car rendering
- Custom target tracking

### Sample Outputs

**Checkerboard Detection:**
- Detected corners highlighted in real-time
- Sub-pixel refinement visualization

**Virtual Object Rendering:**
- 3D car floating above checkerboard
- Maintains correct perspective and orientation
- Stable tracking across camera movements

## 🚀 Installation

### Prerequisites
```bash
# Required Software
- OpenCV 4.x (with contrib modules for ORB)
- C++11 or higher
- CMake 3.10+
- Webcam or video input device
- OpenGL (optional, for advanced rendering)
```

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/ar-calibration-system.git
cd ar-calibration-system
```

2. **Install OpenCV**

**macOS:**
```bash
brew install opencv
```

**Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install libopencv-dev
```

**Windows:**
Download from [OpenCV releases](https://opencv.org/releases/)

3. **Build the project**
```bash
mkdir build
cd build
cmake ..
make
```

4. **Prepare calibration target**
- Print a checkerboard pattern (9×6 or 8×5 internal corners)
- Mount on flat, rigid surface
- Ensure high-contrast, clear edges
- Avoid glossy or reflective surfaces

## 💻 Usage

### Calibration Workflow

#### Step 1: Run the Calibration Program
```bash
./ar_calibration --camera 0
```

#### Step 2: Capture Calibration Images
**Keyboard Controls:**
- `s` - Save current frame as calibration image
- `c` - Perform calibration (requires ≥5 images)
- `w` - Write calibration parameters to file
- `q` - Quit

**Best Practices:**
- Capture 5-10 images from different angles
- Cover full frame with different board positions
- Include rotations and tilts
- Avoid motion blur

#### Step 3: View Calibration Results
```bash
# After pressing 'c', system displays:
Camera Matrix:
[fx  0  cx]
[0  fy  cy]
[0   0   1]

Distortion Coefficients: [k1, k2, p1, p2, k3]
Re-projection Error: 0.35 pixels
```

#### Step 4: Run AR Application
```bash
# Load saved calibration
./ar_application --calibration calibration.yaml --camera 0
```

### AR Rendering Mode

**Keyboard Controls:**
- `a` - Toggle 3D axes display
- `v` - Toggle virtual object rendering
- `f` - Toggle feature detection
- `r` - Reset pose estimation
- `ESC` - Exit

### Custom Target Tracking (Extension)

```bash
# Capture reference target image
./custom_target_capture --output target.png

# Run AR with custom target
./ar_custom_target --target target.png --camera 0
```

## 🔧 System Pipeline

### Complete Processing Flow

```
Camera Input
    ↓
Grayscale Conversion (cvtColor)
    ↓
Checkerboard Detection (findChessboardCorners)
    ↓
Corner Refinement (cornerSubPix)
    ↓
[User Saves Multiple Calibration Images]
    ↓
Camera Calibration (calibrateCamera)
    → Camera Matrix (K)
    → Distortion Coefficients (D)
    ↓
Real-time Video Stream
    ↓
Corner Detection per Frame
    ↓
Pose Estimation (solvePnP)
    → Rotation Vector (rvec)
    → Translation Vector (tvec)
    ↓
3D Point Projection (projectPoints)
    ↓
Virtual Object Rendering
    ↓
Display AR Result
```

## 📐 Technical Implementation

### Task 1: Detect and Extract Target Corners

**Objective:** Identify checkerboard internal corners with sub-pixel accuracy

**Implementation:**
```cpp
bool detectChessboard(const cv::Mat& frame, 
                     std::vector<cv::Point2f>& corners) {
    cv::Mat gray;
    cv::cvtColor(frame, gray, cv::COLOR_BGR2GRAY);
    
    // Detect corners
    cv::Size patternSize(9, 6);  // Internal corners
    bool found = cv::findChessboardCorners(gray, patternSize, 
                                          corners, 
                                          cv::CALIB_CB_ADAPTIVE_THRESH | 
                                          cv::CALIB_CB_NORMALIZE_IMAGE);
    
    if (found) {
        // Refine corner locations to sub-pixel accuracy
        cv::cornerSubPix(gray, corners, 
                        cv::Size(11, 11),      // Search window
                        cv::Size(-1, -1),      // Dead zone
                        cv::TermCriteria(cv::TermCriteria::EPS + 
                                        cv::TermCriteria::COUNT, 
                                        30, 0.1));
        
        // Draw detected corners
        cv::drawChessboardCorners(frame, patternSize, corners, found);
    }
    
    return found;
}
```

**Challenges:**
- Lighting reflections on glossy surfaces
- Motion blur from camera movement
- Perspective distortions at extreme angles
- Shadow effects on checkerboard

### Task 2: Select Calibration Images

**Objective:** Map 2D image corners to 3D world coordinates

**3D World Coordinate System:**
```cpp
std::vector<cv::Point3f> create3DPoints(int rows, int cols) {
    std::vector<cv::Point3f> points;
    
    // Origin at top-left corner (0,0,0)
    // X increases horizontally, Y increases vertically down
    // Z = 0 (flat checkerboard plane)
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            points.push_back(cv::Point3f(j, i, 0.0f));
        }
    }
    
    return points;
}
```

**Storage:**
```cpp
// When user presses 's'
if (cornersDetected) {
    corner_list.push_back(detected_corners);  // 2D points
    point_list.push_back(create3DPoints(6, 9)); // 3D points
    std::cout << "Saved calibration image " 
              << corner_list.size() << std::endl;
}
```

### Task 3: Camera Calibration

**Objective:** Compute intrinsic camera parameters and distortion coefficients

**Camera Matrix (K):**
```
     [fx   0   cx]
K =  [ 0  fy   cy]
     [ 0   0    1]

Where:
- fx, fy: Focal lengths in pixels
- cx, cy: Principal point (image center)
```

**Implementation:**
```cpp
bool calibrateCamera(const std::vector<std::vector<cv::Point3f>>& point_list,
                    const std::vector<std::vector<cv::Point2f>>& corner_list,
                    cv::Size imageSize,
                    cv::Mat& camera_matrix,
                    cv::Mat& distortion_coefficients) {
    
    // Initialize camera matrix
    camera_matrix = cv::Mat::eye(3, 3, CV_64F);
    camera_matrix.at<double>(0, 2) = imageSize.width / 2.0;
    camera_matrix.at<double>(1, 2) = imageSize.height / 2.0;
    
    // Initialize distortion coefficients
    distortion_coefficients = cv::Mat::zeros(5, 1, CV_64F);
    
    // Calibrate
    std::vector<cv::Mat> rvecs, tvecs;
    double rms = cv::calibrateCamera(point_list, corner_list, 
                                     imageSize, 
                                     camera_matrix, 
                                     distortion_coefficients,
                                     rvecs, tvecs);
    
    std::cout << "Re-projection error: " << rms << " pixels" << std::endl;
    std::cout << "Camera Matrix:\n" << camera_matrix << std::endl;
    std::cout << "Distortion Coefficients:\n" 
              << distortion_coefficients << std::endl;
    
    return rms < 1.0;  // Good calibration if error < 1 pixel
}
```

**Saving Calibration Data:**
```cpp
void saveCalibration(const std::string& filename,
                    const cv::Mat& camera_matrix,
                    const cv::Mat& distortion_coefficients) {
    cv::FileStorage fs(filename, cv::FileStorage::WRITE);
    fs << "camera_matrix" << camera_matrix;
    fs << "distortion_coefficients" << distortion_coefficients;
    fs.release();
}
```

### Task 4: Real-time Pose Estimation

**Objective:** Calculate camera position and orientation relative to target

**Implementation:**
```cpp
bool estimatePose(const std::vector<cv::Point2f>& corners,
                 const std::vector<cv::Point3f>& object_points,
                 const cv::Mat& camera_matrix,
                 const cv::Mat& distortion_coefficients,
                 cv::Mat& rvec, cv::Mat& tvec) {
    
    // Solve PnP (Perspective-n-Point)
    bool success = cv::solvePnP(object_points, corners,
                                camera_matrix, distortion_coefficients,
                                rvec, tvec,
                                false,  // Don't use extrinsic guess
                                cv::SOLVEPNP_ITERATIVE);
    
    if (success) {
        std::cout << "Rotation Vector: " << rvec.t() << std::endl;
        std::cout << "Translation Vector: " << tvec.t() << std::endl;
    }
    
    return success;
}
```

**Interpretation:**
- **Translation Vector (tvec):** Camera position in world coordinates
  - Side-to-side movement changes X
  - Up-down movement changes Y
  - Forward-backward changes Z
- **Rotation Vector (rvec):** Camera orientation (axis-angle representation)
  - Tilting changes pitch
  - Panning changes yaw
  - Rolling changes roll

### Task 5: Project 3D Points

**Objective:** Transform 3D world coordinates to 2D image coordinates

**3D Axes Visualization:**
```cpp
void drawAxes(cv::Mat& frame,
             const cv::Mat& camera_matrix,
             const cv::Mat& distortion_coefficients,
             const cv::Mat& rvec, const cv::Mat& tvec) {
    
    // Define 3D axis points
    std::vector<cv::Point3f> axisPoints = {
        cv::Point3f(0, 0, 0),     // Origin
        cv::Point3f(3, 0, 0),     // X-axis (red)
        cv::Point3f(0, 3, 0),     // Y-axis (green)
        cv::Point3f(0, 0, -3)     // Z-axis (blue)
    };
    
    // Project to 2D
    std::vector<cv::Point2f> imagePoints;
    cv::projectPoints(axisPoints, rvec, tvec,
                     camera_matrix, distortion_coefficients,
                     imagePoints);
    
    // Draw axes
    cv::line(frame, imagePoints[0], imagePoints[1], 
             cv::Scalar(0, 0, 255), 3);  // X - Red
    cv::line(frame, imagePoints[0], imagePoints[2], 
             cv::Scalar(0, 255, 0), 3);  // Y - Green
    cv::line(frame, imagePoints[0], imagePoints[3], 
             cv::Scalar(255, 0, 0), 3);  // Z - Blue
}
```

**Corner Projection:**
```cpp
void projectCorners(cv::Mat& frame,
                   const std::vector<cv::Point3f>& object_points,
                   const cv::Mat& rvec, const cv::Mat& tvec,
                   const cv::Mat& camera_matrix,
                   const cv::Mat& distortion_coefficients) {
    
    std::vector<cv::Point2f> projected_points;
    cv::projectPoints(object_points, rvec, tvec,
                     camera_matrix, distortion_coefficients,
                     projected_points);
    
    // Draw projected points
    for (const auto& pt : projected_points) {
        cv::circle(frame, pt, 5, cv::Scalar(0, 255, 255), -1);
    }
}
```

### Task 6: Virtual 3D Object Rendering

**Objective:** Render a virtual 3D car model with correct perspective

**3D Car Model Definition:**
```cpp
std::vector<cv::Point3f> createCarModel() {
    std::vector<cv::Point3f> car;
    float height = 2.0f;
    float length = 4.0f;
    float width = 2.0f;
    
    // Car body (elevated above checkerboard)
    // Bottom rectangle
    car.push_back(cv::Point3f(1, 1, height));
    car.push_back(cv::Point3f(1+length, 1, height));
    car.push_back(cv::Point3f(1+length, 1+width, height));
    car.push_back(cv::Point3f(1, 1+width, height));
    
    // Top rectangle (roof)
    car.push_back(cv::Point3f(1.5, 1.5, height+1));
    car.push_back(cv::Point3f(1+length-0.5, 1.5, height+1));
    car.push_back(cv::Point3f(1+length-0.5, 1+width-0.5, height+1));
    car.push_back(cv::Point3f(1.5, 1+width-0.5, height+1));
    
    // Wheels (circles approximated by points)
    // Front-left wheel
    addWheel(car, cv::Point3f(1.5, 0.5, height), 0.3);
    // Front-right wheel
    addWheel(car, cv::Point3f(1.5, 1+width+0.5, height), 0.3);
    // Rear-left wheel
    addWheel(car, cv::Point3f(1+length-0.5, 0.5, height), 0.3);
    // Rear-right wheel
    addWheel(car, cv::Point3f(1+length-0.5, 1+width+0.5, height), 0.3);
    
    return car;
}

void addWheel(std::vector<cv::Point3f>& points, 
             cv::Point3f center, float radius) {
    int segments = 16;
    for (int i = 0; i < segments; i++) {
        float angle = 2 * CV_PI * i / segments;
        points.push_back(cv::Point3f(
            center.x + radius * cos(angle),
            center.y + radius * sin(angle),
            center.z
        ));
    }
}
```

**Rendering:**
```cpp
void renderCar(cv::Mat& frame,
              const cv::Mat& rvec, const cv::Mat& tvec,
              const cv::Mat& camera_matrix,
              const cv::Mat& distortion_coefficients) {
    
    std::vector<cv::Point3f> car_model = createCarModel();
    std::vector<cv::Point2f> car_image_points;
    
    // Project 3D car to 2D image
    cv::projectPoints(car_model, rvec, tvec,
                     camera_matrix, distortion_coefficients,
                     car_image_points);
    
    // Draw car body
    for (int i = 0; i < 4; i++) {
        cv::line(frame, car_image_points[i], 
                car_image_points[(i+1)%4], 
                cv::Scalar(0, 255, 0), 2);
        cv::line(frame, car_image_points[i+4], 
                car_image_points[((i+1)%4)+4], 
                cv::Scalar(0, 255, 0), 2);
        cv::line(frame, car_image_points[i], 
                car_image_points[i+4], 
                cv::Scalar(0, 255, 0), 2);
    }
    
    // Draw wheels
    // ... (connect wheel points)
}
```

### Task 7: Robust Feature Detection

**Objective:** Detect and track stable keypoints using ORB

**ORB Feature Detection:**
```cpp
void detectORBFeatures(const cv::Mat& frame) {
    // Create ORB detector
    cv::Ptr<cv::ORB> orb = cv::ORB::create(
        500,        // Max number of features
        1.2f,       // Scale factor
        8,          // Number of pyramid levels
        31,         // Edge threshold
        0,          // First level
        2,          // WTA_K
        cv::ORB::HARRIS_SCORE,  // Score type
        31,         // Patch size
        20          // Fast threshold
    );
    
    // Convert to grayscale
    cv::Mat gray;
    cv::cvtColor(frame, gray, cv::COLOR_BGR2GRAY);
    
    // Detect and compute
    std::vector<cv::KeyPoint> keypoints;
    cv::Mat descriptors;
    orb->detectAndCompute(gray, cv::Mat(), keypoints, descriptors);
    
    // Visualize keypoints
    cv::Mat output;
    cv::drawKeypoints(frame, keypoints, output, 
                     cv::Scalar(0, 255, 0),
                     cv::DrawMatchesFlags::DRAW_RICH_KEYPOINTS);
    
    cv::imshow("ORB Features", output);
    
    std::cout << "Detected " << keypoints.size() 
              << " keypoints" << std::endl;
}
```

**Properties:**
- **Scale Invariant:** Detects features at multiple scales
- **Rotation Invariant:** Uses orientation assignment
- **Fast:** Faster than SIFT/SURF
- **Binary Descriptors:** Efficient matching with Hamming distance

## 📊 Mathematical Foundations

### Camera Projection Model

**Pinhole Camera Model:**
```
     [u]       [fx  0  cx]   [X]
s *  [v]  =    [0  fy cy] * [Y]
     [1]       [0   0   1]   [Z]

Where:
- (X, Y, Z): 3D point in camera coordinates
- (u, v): 2D point in image coordinates
- s: Scale factor (depth)
```

### World to Camera Transformation

**Rotation and Translation:**
```
[Xc]       [R11 R12 R13] [Xw]   [tx]
[Yc]   =   [R21 R22 R23] [Yw] + [ty]
[Zc]       [R31 R32 R33] [Zw]   [tz]

Where:
- (Xw, Yw, Zw): Point in world coordinates
- (Xc, Yc, Zc): Point in camera coordinates
- R: 3×3 rotation matrix
- t: 3×1 translation vector
```

### Rotation Vector to Matrix

**Rodrigues' Formula:**
```cpp
cv::Mat rvec, rmat;
cv::Rodrigues(rvec, rmat);  // Convert axis-angle to matrix
```

### Lens Distortion Model

**Radial Distortion:**
```
x_distorted = x * (1 + k1*r² + k2*r⁴ + k3*r⁶)
y_distorted = y * (1 + k1*r² + k2*r⁴ + k3*r⁶)

Where r² = x² + y²
```

**Tangential Distortion:**
```
x_distorted = x + [2*p1*x*y + p2*(r² + 2*x²)]
y_distorted = y + [p1*(r² + 2*y²) + 2*p2*x*y]
```

### PnP (Perspective-n-Point) Problem

**Objective:** Find [R|t] given:
- 3D points in world coordinates
- Corresponding 2D projections
- Camera intrinsics

**Iterative Algorithm:**
1. Initialize pose estimate
2. Project 3D points using current pose
3. Minimize re-projection error
4. Update pose
5. Repeat until convergence

## 🗂️ Project Structure

```
.
├── src/
│   ├── main.cpp                    # Main AR application
│   ├── calibration.cpp             # Calibration routines
│   ├── detection.cpp               # Checkerboard detection
│   ├── pose_estimation.cpp         # PnP and pose tracking
│   ├── projection.cpp              # 3D to 2D projection
│   ├── rendering.cpp               # Virtual object rendering
│   ├── orb_features.cpp            # ORB feature detection
│   └── custom_target.cpp           # Custom target tracking
├── include/
│   ├── calibration.h
│   ├── detection.h
│   ├── pose_estimation.h
│   ├── projection.h
│   ├── rendering.h
│   ├── orb_features.h
│   └── custom_target.h
├── data/
│   ├── calibration.yaml            # Saved camera parameters
│   ├── checkerboard_pattern.pdf    # Printable calibration target
│   └── test_images/                # Sample calibration images
├── models/
│   └── car_model.obj               # 3D car model (optional)
├── docs/
│   ├── calibration_guide.md
│   ├── report.pdf
│   └── demo_videos/
├── CMakeLists.txt
└── README.md
```

## 🔬 Extensions

### Custom Target Tracking

**Feature-Based AR on Arbitrary Objects:**

**Step 1: Capture Reference Image**
```cpp
// Capture and store reference target
cv::Mat reference_image = captureReferenceTarget();
cv::imwrite("target_reference.png", reference_image);
```

**Step 2: Extract Features**
```cpp
cv::Ptr<cv::ORB> orb = cv::ORB::create();
std::vector<cv::KeyPoint> keypoints_ref;
cv::Mat descriptors_ref;

orb->detectAndCompute(reference_image, cv::Mat(), 
                     keypoints_ref, descriptors_ref);
```

**Step 3: Real-time Matching**
```cpp
void trackCustomTarget(const cv::Mat& frame,
                      const std::vector<cv::KeyPoint>& keypoints_ref,
                      const cv::Mat& descriptors_ref) {
    
    // Detect features in current frame
    std::vector<cv::KeyPoint> keypoints_frame;
    cv::Mat descriptors_frame;
    orb->detectAndCompute(frame, cv::Mat(), 
                         keypoints_frame, descriptors_frame);
    
    // Match features using Brute Force Matcher
    cv::BFMatcher matcher(cv::NORM_HAMMING);
    std::vector<cv::DMatch> matches;
    matcher.match(descriptors_ref, descriptors_frame, matches);
    
    // Filter good matches
    double min_dist = 100;
    for (const auto& match : matches) {
        if (match.distance < min_dist) min_dist = match.distance;
    }
    
    std::vector<cv::DMatch> good_matches;
    for (const auto& match : matches) {
        if (match.distance < 3 * min_dist) {
            good_matches.push_back(match);
        }
    }
    
    // Extract matched points
    std::vector<cv::Point2f> pts_ref, pts_frame;
    for (const auto& match : good_matches) {
        pts_ref.push_back(keypoints_ref[match.queryIdx].pt);
        pts_frame.push_back(keypoints_frame[match.trainIdx].pt);
    }
    
    // Compute homography
    if (pts_ref.size() >= 4) {
        cv::Mat H = cv::findHomography(pts_ref, pts_frame, cv::RANSAC);
        
        // Estimate pose from homography
        cv::Mat rvec, tvec;
        decomposeHomography(H, camera_matrix, rvec, tvec);
        
        // Render virtual object
        renderVirtualObject(frame, rvec, tvec);
    }
}
```

**Step 4: Homography Decomposition**
```cpp
void decomposeHomography(const cv::Mat& H,
                        const cv::Mat& camera_matrix,
                        cv::Mat& rvec, cv::Mat& tvec) {
    
    std::vector<cv::Mat> rvecs, tvecs, normals;
    int solutions = cv::decomposeHomographyMat(H, camera_matrix,
                                               rvecs, tvecs, normals);
    
    // Select best solution (usually first one)
    rvec = rvecs[0];
    tvec = tvecs[0];
}
```

**Applications:**
- AR on business cards
- Product visualization on packaging
- Interactive posters
- Book cover augmentation

## 🎯 Future Enhancements

- [ ] Multiple target tracking simultaneously
- [ ] Marker-less AR using natural features
- [ ] 3D model import (OBJ, FBX formats)
- [ ] Realistic lighting and shadows
- [ ] Occlusion handling
- [ ] SLAM integration for room-scale AR
- [ ] Mobile platform support (iOS/Android)
- [ ] GPU acceleration (CUDA/OpenCL)
- [ ] Advanced rendering (PBR materials)
- [ ] Multi-camera calibration
- [ ] Depth sensor integration (RealSense, Kinect)
- [ ] Cloud-based model storage

## 🔧 Troubleshooting

### Common Issues

**1. Checkerboard Not Detected**
- Ensure high contrast between black and white squares
- Avoid glossy surfaces (use matte printing)
- Check lighting (avoid shadows and reflections)
- Verify correct pattern size in code
- Try adaptive thresholding parameters

**2. High Re-projection Error**
- Capture more calibration images (10-15 recommended)
- Cover entire frame with different angles
- Avoid motion blur
- Ensure target is flat and rigid
- Check for lens distortion artifacts

**3. Unstable Pose Estimation**
- Improve lighting conditions
- Increase checkerboard size
- Use higher resolution camera
- Filter pose estimates (Kalman filter)
- Reduce motion speed

**4. Virtual Object Jittering**
- Apply temporal smoothing to rvec/tvec
- Increase feature detection quality
- Use predictive tracking
- Optimize camera exposure

**5. Poor Feature Matching**
- Adjust ORB parameters (nfeatures, scaleFactor)
- Use ratio test for matches
- Increase RANSAC threshold
- Try different feature detectors (SIFT, SURF)

### Performance Optimization

**Frame Rate Improvements:**
```cpp
// Multi-threading
cv::parallel_for_(cv::Range(0, num_tasks), 
    [&](const cv::Range& range) {
        // Parallel processing
    });

// Reduce resolution
cv::resize(frame, frame, cv::Size(), 0.5, 0.5);

// Skip detection frames
if (frame_count % skip_frames == 0) {
    detectChessboard(frame, corners);
}
```

## 🤝 Acknowledgments

- **Atharva Nayak & Akshaj Raut** - Collaborative development and implementation
- **OpenCV Community** - Computer vision library and calibration tools
- **OpenGL Community** - 3D graphics rendering
- **ORB Developers** - Fast and efficient feature detection
- **Course Instructors** - Project guidance and AR principles

### Resources
- OpenCV Camera Calibration: https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html
- Augmented Reality Basics: https://opencv.org/university/free-opencv-course/
- PnP Algorithms: https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

**Atharva Nayak** (002322653)
- GitHub: [@atharva-nayak](https://github.com/atharva-nayak)

**Akshaj Raut** (002337519)
- GitHub: [@akshaj-raut](https://github.com/akshaj-raut)

## 📸 Results Gallery

### Calibration Process

| Step | Image |
|------|-------|
| Target Detection | Corners highlighted |
| Saved Images | Multiple angles |
| Calibration Result | Error < 0.5px |

### AR Rendering

| Feature | Result |
|---------|--------|
| 3D Axes | RGB axes at origin |
| Virtual Car | Perspective-correct |
| Custom Target | Card-based tracking |
| ORB Features | Keypoint visualization |

---

⭐ If you found this project helpful, please consider giving it a star!

## 🐛 Issues & Contributions

Found a bug or have a feature request? Please open an issue on the [Issues](https://github.com/yourusername/ar-calibration-system/issues) page.

Contributions are welcome! Please fork the repository and submit a pull request.

---

**Note**: This project was developed as part of a Pattern Recognition and Computer Vision course (Project 4 - Camera Calibration and Augmented Reality - January 2025).