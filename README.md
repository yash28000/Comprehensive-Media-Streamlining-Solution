# 📽️ CDN Architecture - Media Transcoding Pipeline on AWS

## 🔧 Architecture Overview
<img width="1202" alt="Screenshot 2024-09-07 at 11 32 49 PM" src="https://github.com/user-attachments/assets/c157c848-6dd5-437e-a23d-9b668bd33a88">

---

## 🧩 Components

- **Upload Bucket (Amazon S3)**  
  Stores the user-uploaded raw video files.

- **SQS (Simple Queue Service)**  
  Captures upload events and sends messages for further processing.

- **AWS Lambda (Node.js)**  
  Listens to the SQS queue and triggers ECS tasks automatically.

- **ECS (Elastic Container Service)**  
  Runs Docker containers for video transcoding using FFmpeg.

- **Docker (Ubuntu + FFmpeg)**  
  The container processes media files into desired formats/resolutions.

- **Output Bucket (Amazon S3)**  
  Stores the transcoded media files for delivery or download.

---

## 🚀 Use Case

- Automatic media file transcoding
- Scalable media pipeline for video hosting platforms
- Integration with CDN for fast video delivery

---

## 🛠️ Technologies Used

- AWS S3 (Upload & Output)
- AWS SQS (Messaging)
- AWS Lambda (Event Trigger)
- AWS ECS (Task Orchestration)
- Docker (FFmpeg-based Transcoder)
- FFmpeg (Media conversion and processing)

---

## ⚙️ How It Works

1. A user uploads a video file to the **Upload S3 Bucket**.
2. This event sends a message to the **SQS Queue**.
3. **AWS Lambda** listens for messages and triggers an **ECS Task**.
4. **ECS** runs a **Docker container** with FFmpeg on Ubuntu to transcode the video.
5. The processed output is stored in the **Output S3 Bucket**.

---

## 📦 Getting Started

### Prerequisites

- AWS account (S3, SQS, Lambda, ECS access)
- AWS CLI configured
- Docker installed locally
- Node.js (for Lambda)

### Steps

1. Create 2 S3 Buckets:  
   - `upload-bucket`  
   - `output-bucket`

2. Set up an SQS Queue and configure your upload bucket to send notifications to it.

3. Deploy a Lambda function in Node.js that:
   - Listens to the SQS Queue
   - Triggers ECS Task with media file details

4. Create an ECS Task Definition with:
   - Docker container (FFmpeg + Ubuntu)
   - Auto pull from ECR or public image repo

5. Test the pipeline:
   - Upload a video to the upload bucket
   - Monitor ECS and check the output in the output bucket

---
