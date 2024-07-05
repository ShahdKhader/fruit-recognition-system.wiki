# Fruit Recognition System

## Overview

The Fruit Recognition System is a Java-based application designed to classify fruits based on their sweetness and color using a neural network. The system includes a graphical user interface (GUI) developed with JavaFX to facilitate user interaction.

## Features

- Build a neural network with customizable parameters.
- Load training data from a file.
- Train the neural network using different activation functions.
- Test the neural network with user-provided inputs.
- Display the classification result visually.

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 8 or higher
- JavaFX SDK
- An Integrated Development Environment (IDE) like IntelliJ IDEA or Eclipse

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/fruit-recognition-system.git
2. Open the project in your preferred IDE.
3. Ensure that JavaFX is properly configured in your IDE.

### Running the Application

1. Navigate to the `HelloApplication` class.
2. Run the `main` method to launch the application.

## Usage

### Building the Neural Network

1. Specify the number of hidden neurons in the "Hidden Neurons" text field.
2. Click the "Build Network" button to initialize the neural network.

### Loading Training Data

1. Click the "Choose File" button.
2. Select a training data file (e.g., `fruit.txt`) from your file system.

### Training the Neural Network

1. Enter the learning rate, number of epochs, and the goal error in their respective text fields.
2. Select the activation functions for the hidden and output layers from the dropdown menus.
3. Click the "Train Network" button to start training.

### Testing the Neural Network

1. Enter the sweetness and color values in their respective text fields.
2. Click the "Test Network" button to classify the fruit.
3. The result will be displayed visually and in the output area.

## File Structure

- `src/main/java/com/example/hw2ai/`
  - `FruitRecognitionSystem.java`: Contains the logic for the neural network.
  - `HelloApplication.java`: Entry point for the JavaFX application.
  - `HelloController.java`: Controller for handling UI interactions.

- `src/main/resources/com/example/hw2ai/`
  - `hello-view.fxml`: Layout file for the JavaFX GUI.

## Detailed Code Explanation

### FruitRecognitionSystem.java

#### Initialization
- `buildNeuralNetwork(int inputNeurons, int hiddenNeurons, int outputNeurons)`: Initializes the neural network with specified neurons.
- `initializeWeights(int rows, int cols)`: Initializes the weights of the network.

#### Training Data Preparation
- `prepareTrainingData(String fileName)`: Loads and prepares training data from a file.

#### Training
- `trainNeuralNetwork(double learningRate, int epochs, double goal, String hidden, String output)`: Trains the neural network with the specified parameters.

#### Testing
- `testNeuralNetwork(double sweetness, double color, String hidden, String output)`: Tests the neural network with the provided inputs.

### HelloApplication.java

#### start(Stage stage)
- Loads and displays the JavaFX GUI.

### HelloController.java

#### UI Interactions
- `chooseFileClicked(ActionEvent event)`: Handles file selection for training data.
- `buildNeuralNetwork()`: Initializes the neural network.
- `trainNeuralNetwork()`: Starts the training process.
- `testNeuralNetwork()`: Tests the neural network and displays the result.

## Contributing

1. Fork the repository.
2. Create a new branch (`git checkout -b feature-branch`).
3. Commit your changes (`git commit -m 'Add new feature'`).
4. Push to the branch (`git push origin feature-branch`).
5. Open a pull request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgements

- Inspiration for this project came from various machine learning and neural network resources.
