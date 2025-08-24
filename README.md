# 🌸 Flower Detection Model UI

A beautiful and interactive web application for flower classification using a trained deep learning model.

## Features

- 📤 **Image Upload**: Upload flower images from your device
- 📹 **Webcam Support**: Take photos directly using your webcam
- 🎨 **Beautiful UI**: Modern and responsive design with gradients and animations
- 📊 **Detailed Results**: Shows prediction confidence and top 3 predictions
- 💡 **User-friendly**: Easy-to-use interface with helpful tips

## Supported Flower Types

The model can identify the following flower types:
- Daisy 🌼
- Dandelion
- Rose 🌹
- Sunflower 🌻
- Tulip 🌷
- Lily
- Orchid
- Carnation
- Iris
- Marigold
- Chrysanthemum
- Hibiscus
- Lavender
- Poppy
- Jasmine

## Installation

1. Make sure you have Python 3.8+ installed
2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. Run the application:
   ```bash
   streamlit run flower_detection_app.py
   ```

2. Open your web browser and go to the URL shown in the terminal (usually `http://localhost:8501`)

3. Choose your input method:
   - **Upload Image**: Click "Browse files" and select a flower image
   - **Use Webcam**: Click the camera button to take a photo

4. View the prediction results with confidence scores!

## Model Information

- **Architecture**: Convolutional Neural Network (CNN)
- **Input Size**: 224x224x3 (RGB images)
- **Classes**: 15 different flower types
- **Weights**: Loaded from `best_val_acc_model.weights.h5`

## Tips for Best Results

- Use clear, well-lit images
- Ensure the flower is the main subject in the image
- Avoid blurry or very dark images
- Try different angles if the first prediction seems incorrect

## File Structure

```
flower_detection_model/
├── flower_detection_app.py    # Main application file
├── best_val_acc_model.weights.h5    # Pre-trained model weights
├── requirements.txt           # Python dependencies
└── README.md                 # This file
```

## Troubleshooting

If you encounter any issues:

1. **Model loading errors**: Ensure the `best_val_acc_model.weights.h5` file is in the same directory
2. **Camera not working**: Check browser permissions for camera access
3. **Slow predictions**: The first prediction might take longer as the model loads

## Customization

You can customize the application by:
- Modifying the `FLOWER_CLASSES` list to match your model's classes
- Adjusting the model architecture in the `load_model()` function
- Changing the UI colors and styling in the CSS section

Enjoy classifying flowers! 🌸
