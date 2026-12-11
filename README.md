# KNN Iris Classifier

This project demonstrates a K-Nearest Neighbors (KNN) classifier for the Iris dataset. The application allows users to:
1. Tune the hyperparameter `k` (number of neighbors).
2. Evaluate the model's performance (accuracy and balanced accuracy).
3. Predict the iris species based on user-provided input.

## Features
- Hyperparameter tuning for KNN (`k` selection).
- Model training and evaluation.
- Console-based user input for custom predictions.
- Performance metrics: Accuracy and Balanced Accuracy.

## Requirements
Ensure you have the following installed:
- Python 3.x
- pandas
- scikit-learn
- streamlit

## Setup
1. Clone the repository:
   ```bash
  git clone [https://github.com/beep3264/CAU-AID-Class.git](https://github.com/beep3264/CAU-AID-Class.git)

## Usage
1. Run the script:
   ```bash
   python lec13_base.py


## Example

 ```text
Enter the number of neighbors (k) for KNN: 3
Model Accuracy: 0.96
Balanced Accuracy: 0.95
Enter the sepal.length and petal.length for the iris in the format 'sepal_length, petal_length': 5.1,1.8
Predicted Label: Virginica
```



## Notes
Ensure that the input for predictions is numeric and follows the correct format (value1, value2).

Modify the dataset loading path in the script if necessary.


## License
This project is licensed under the [MIT License](LICENSE).

## Author
Developed by [김아현](https://github.com/beep3264)
