
# AI-Powered Vehicle Detection and Counting System

## Student Information
- Student: Ali Abed
- Course: ITAI 1378 - Computer Vision and AI
- Semester: Fall 2026

## Project Overview
This project uses computer vision and artificial intelligence
to detect, track, and count vehicles in traffic videos.

The system detects cars, motorcycles, buses, and trucks
and counts vehicles as they cross a virtual counting line.

## Technologies Used
- Python
- YOLOv8n
- ByteTrack
- OpenCV
- Google Colab
- Pandas
- Matplotlib

## System Workflow
1. Upload a traffic video.
2. Detect vehicles using YOLOv8.
3. Track vehicles using ByteTrack.
4. Count vehicles crossing a virtual line.
5. Generate an annotated output video.
6. Export results, charts, and performance metrics.

## Initial Performance Results

| Metric | Target | Actual |
|---|---|---|
| Counting Agreement | 85% | 97.53% |
| Precision | 85% | 100% |
| Recall | 80% | 43.66% |
| Processing Speed | 10 FPS | 36.14 FPS |

The system achieved three out of four performance targets.

## Confidence Threshold Experiment

| Confidence Threshold | Vehicles Detected |
|---|---|
| 0.25 | 10 |
| 0.50 | 6 |
| 0.75 | 2 |

A confidence threshold of 0.50 was retained for
the baseline system.

## Limitations
- Difficulty detecting distant and blurry vehicles.
- Vehicles may be missed due to occlusion.
- Tracking errors may affect vehicle counts.
- Additional testing on unseen videos is needed.

## How to Run
1. Open the notebook in Google Colab.
2. Enable GPU acceleration if available.
3. Run the installation and setup cells.
4. Upload a traffic video.
5. Run the detection and counting cells.
6. Review the generated results.

## Repository Structure
- notebooks/ - Project notebook
- results/ - Experimental results and output files
- docs/ - Project documentation
- requirements.txt - Required Python libraries

## Video Source
https://pixabay.com/videos/car-road-transportation-vehicle-2165/

## Demo Video
Link will be added after recording.

## Conclusion
The project demonstrates how AI can automate vehicle
detection, tracking, and counting. Although the system
achieved strong counting agreement and processing speed
on the initial video, detection recall requires improvement.

## Demo Video

[Watch the Vehicle Detection and Counting Demo](https://drive.google.com/file/d/1ZXfv4IdSd9bAOnxg6Spjuxuf2NjCnDMT/view?usp=sharing)
