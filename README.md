# 🌸 Flower Detection AI

A beautiful and interactive web application for flower classification using a PyTorch ResNet50 deep learning model.

## Features

- 📤 **Image Upload**: Upload flower images from your device
- 📹 **Webcam Support**: Take photos directly using your webcam
- 🎨 **Beautiful UI**: Modern and responsive design with gradients and animations
- 📊 **Detailed Results**: Shows prediction confidence and top predictions
- 🎯 **Confidence Threshold**: Adjustable confidence settings for accuracy control
- 💡 **User-friendly**: Easy-to-use interface with helpful tips

## Supported Flower Types

The ResNet50 model can identify the following 5 flower types:
- 🌼 **Daisy**
- **Dandelion** 
- 🌹 **Rose**
- 🌻 **Sunflower**
- 🌷 **Tulip**

## Installation

1. Make sure you have Python 3.8+ installed
2. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Run the application:

   ```bash
   streamlit run app.py
   ```

2. Open your web browser and go to the URL shown in the terminal (usually `http://localhost:8501`)

3. Choose your input method:
   - **Upload Image**: Click "Browse files" and select a flower image
   - **Use Webcam**: Click the camera button to take a photo

4. Adjust the confidence threshold in the sidebar for more accurate predictions

5. View the prediction results with confidence scores!

## Model Information

- **Architecture**: ResNet50 CNN (PyTorch)
- **Input Size**: 224x224x3 (RGB images)
- **Classes**: 5 flower types
- **Weights**: Loaded from `flower_classification.pth`
- **Framework**: PyTorch
- **Preprocessing**: ImageNet normalization
- **Depth**: 50 layers with residual connections

## Tips for Best Results

- Use clear, well-lit images
- Ensure the flower is the main subject in the image
- Avoid blurry or very dark images
- Try different angles if the first prediction seems incorrect
- Adjust confidence threshold for better accuracy control

## File Structure

```text
flower_detection_model/
├── app.py                     # Main Streamlit application
├── flower_classification.pth  # PyTorch ResNet50 model weights
├── requirements.txt           # Python dependencies
└── README.md                  # This file
```

## Troubleshooting

If you encounter any issues:

1. **Model loading errors**: Ensure the `flower_classification.pth` file is in the same directory
2. **PyTorch not found**: Install PyTorch with `pip install torch torchvision`
3. **Camera not working**: Check browser permissions for camera access
4. **Slow predictions**: The first prediction might take longer as the model loads

## Customization

You can customize the application by:

- Modifying the flower classes in the `load_model()` function
- Adjusting the confidence threshold default value
- Changing the UI colors and styling in the CSS section
- Adding new preprocessing transforms for different image types

Enjoy classifying flowers! 🌸
