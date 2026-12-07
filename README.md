Iris Flower Classification Using Machine Learning

Project Overview:
This project uses Machine Learning algorithms to classify Iris flowers into three species:
- Iris-setosa
- Iris-versicolor
- Iris-virginica

The prediction is based on four flower measurements:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Dataset:
The Iris Classification Dataset contains flower measurements and their corresponding species labels.

 Technologies Used:
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Pickle

Machine Learning Algorithms:
Three algorithms were trained and compared:
1. k-Nearest Neighbors (k-NN)
2. Logistic Regression
3. Decision Tree

Model Accuracy:
Algorithm and Accuracy :

k-NN : 93.33% 
Logistic Regression : 93.33% 
Decision Tree : 93.33% 

The k-NN model was selected as the best model based on its weighted precision and F1-score.

 Example Prediction:

Input measurements:
- Sepal Length: 5.1
- Sepal Width: 3.5
- Petal Length: 1.4
- Petal Width: 0.2

Predicted Species: "Iris-setosa"

 Project Files:
- `Iris_Classification.ipynb` – Complete notebook with code and visualizations.
- `iris_best_model.pkl` – Saved trained k-NN model.
- `iris_scaler.pkl` – Saved feature scaler.

 How to Run:
1. Download the notebook and both `.pkl` files.
2. Open the notebook in Google Colab.
3. Upload the dataset and required model files.
4. Run the notebook cells to train and test the models.

 Conclusion:
The project successfully classifies Iris flower species using three Machine Learning algorithms, achieving 93.33% accuracy with all three models.
