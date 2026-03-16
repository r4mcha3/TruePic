# TruePic


## Table of Contents
- Overview
- Features
- Demo
- Architecture
- How It Works
- Tech Stack
- Setup Instructions
- Project Structure
- Contributing
- License

## Overview

**TruePic** is a web application that distinguishes between AI-generated and authentic images.

The user simply uploads an image and **TruePic** outputs instantaneous predictions using a fine-tuned AI model trained to detect subtle cues in synthetic media.

This project aims to help combat misinformation and deepfakes and promote transparency within online content.

## Features

★ Upload images via drag & drop

★ AI-powered image authenticity detection

★ Clean and intuitive web interface

★ Real-time inference powered by backend ML model

★ Dynamic result display with confidence visualization

★ User authentication (via Firebase)

## ML Model Architecture

Details on model structure can be found [here](https://github.com/r4mcha3/Image-Detector).

## Tech Stack

### Frontend
- React.js
- React Router
- Firebase Authentication

### Backend
- FastAPI
- PyTorch
- EfficientNetB3 pre-trained and fine-tuned with Supervised Contrastive Learning
