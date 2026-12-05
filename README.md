# 🧠 Next Word Prediction using RNN

\<p align="center">
&#x20; \<img src="[https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=27&pause=1000&color=8B5CF6&center=true&vCenter=true&width=750&lines=Predicting+the+Next+Word...;Teaching+Machines+to+Understand+Language;Exploring+Deep+Learning+%26+NLP](https://readme-typing-svg.demolab.com?font=Fira+Code\&weight=600\&size=27\&pause=1000\&color=8B5CF6\&center=true\&vCenter=true\&width=750\&lines=Predicting+the+Next+Word...;Teaching+Machines+to+Understand+Language;Exploring+Deep+Learning+%26+NLP)" alt="Typing animation" />
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=for-the-badge\&logo=tensorflow\&logoColor=white)" />
&#x20; \<img src="[https://img.shields.io/badge/Deep%20Learning-RNN-8B5CF6?style=for-the-badge](https://img.shields.io/badge/Deep%20Learning-RNN-8B5CF6?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Domain-NLP-06B6D4?style=for-the-badge](https://img.shields.io/badge/Domain-NLP-06B6D4?style=for-the-badge)" />
\</p>

---

## ✨ About the Project

> *What if a machine could guess the next word just by understanding the words before it?*

This project explores the fascinating world of **Natural Language Processing and Deep Learning** by developing a next-word prediction model using Recurrent Neural Networks (RNNs).

Using a collection of quotes, the model learns sequential word patterns and attempts to predict the most probable next word based on the preceding context.

The goal is to understand how machines process language, represent words numerically, and learn sequential relationships.

---

## 🎯 Project Highlights

| Feature               | Description                   |
| --------------------- | ----------------------------- |
| 📚 Dataset            | Quote dataset                 |
| 🔤 Vocabulary         | 8,978 unique words            |
| 🧩 Training sequences | 85,271                        |
| 🧠 Architecture       | Embedding + SimpleRNN + Dense |
| ⚡ Framework           | TensorFlow / Keras            |
| 🎯 Task               | Next-word prediction          |

---

## ⚙️ Workflow

```mermaid
flowchart TD
    A["📚 Quote Dataset"] --> B["🧹 Text Preprocessing"]
    B --> C["🔤 Tokenization"]
    C --> D["📖 Vocabulary Creation"]
    D --> E["🔗 Sequence Generation"]
    E --> F["📐 Padding"]
    F --> G["🎯 Target Encoding"]
    G --> H["🧠 Embedding Layer"]
    H --> I["🔁 Simple RNN"]
    I --> J["⚡ Dense + Softmax"]
    J --> K["✨ Next Word Prediction"]

    classDef start fill:#312e81,color:#fff,stroke:#8b5cf6
    classDef process fill:#172554,color:#fff,stroke:#38bdf8
    classDef finish fill:#064e3b,color:#fff,stroke:#34d399

    class A start
    class B,C,D,E,F,G,H,I,J process
    class K finish
```

---

## 🧰 Tech Stack

\<p align="center">
&#x20; \<img src="[https://skillicons.dev/icons?i=python,tensorflow](https://skillicons.dev/icons?i=python,tensorflow)" />
\</p>

- **Python** — Core programming
- **NumPy** — Numerical computations
- **Pandas** — Dataset processing
- **Matplotlib & Seaborn** — Data exploration
- **TensorFlow / Keras** — Deep learning and RNN implementation

---

## 🏗️ Model Architecture

The current architecture uses the Keras Sequential API.

```python
model = Sequential([
    Embedding(
        input_dim=10000,
        output_dim=50
    ),
    SimpleRNN(128),
    Dense(10000, activation='softmax')
])
```

### How it works

- **Embedding:** Converts word IDs into dense vector representations.
- **SimpleRNN:** Learns patterns from sequential word inputs.
- **Dense:** Produces scores for possible next words.
- **Softmax:** Converts scores into probabilities.

---

## 🚧 Development Progress

- [x] Dataset exploration
- [x] Text preprocessing
- [x] Tokenization
- [x] Vocabulary generation
- [x] Sequence generation
- [x] Padding sequences
- [x] Target encoding
- [x] RNN architecture
- [ ] Model training
- [ ] Evaluation and prediction
- [ ] LSTM / GRU experimentation
- [ ] Interactive prediction application

---

## 🚀 Future Scope

- Experiment with LSTM and GRU networks.
- Compare different sequence-learning architectures.
- Improve prediction quality.
- Explore attention mechanisms and Transformers.
- Develop an interactive sentence-completion application.

---

## 💻 Getting Started

```bash
git clone https://github.com/YOUR_USERNAME/Next-Word-Prediction-Using-RNN.git

cd Next-Word-Prediction-Using-RNN

pip install -r requirements.txt
```

Open the notebook using Jupyter or Google Colab.

---

## 📁 Project Structure

```text
Next-Word-Prediction-Using-RNN/
│
├── next_word_prediction_rnn.ipynb
├── quote_dataset.csv
├── requirements.txt
└── README.md
```

---

\<p align="center">   \<img src="[https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&pause=1500&color=06B6D4&center=true&vCenter=true&width=600&lines=Learning+Deep+Learning;One+Sequence+at+a+Time+%F0%9F%A7%A0](https://readme-typing-svg.demolab.com?font=Fira+Code\&weight=500\&size=19\&pause=1500\&color=06B6D4\&center=true\&vCenter=true\&width=600\&lines=Learning+Deep+Learning;One+Sequence+at+a+Time+%F0%9F%A7%A0)" /> \</p>

\<p align="center">   \<b>Built with curiosity, Python and Deep Learning.\</b> \</p>
