# Convolutional Neural Networks (CNNs) and Recurrent Neural Networks (RNNs)

## 1. Introduction
Artificial Neural Networks (ANNs) are powerful models inspired by the human brain. Among them, **Convolutional Neural Networks (CNNs)** and **Recurrent Neural Networks (RNNs)** are two of the most widely used architectures.  
CNNs are specialized for **spatial/visual data** while RNNs are designed for **sequential data** such as text or speech.

---

## 2. Convolutional Neural Networks (CNNs)

### 🔹 Overview
- CNNs use **convolutional layers** to extract hierarchical features from data.  
- They are especially effective at recognizing **patterns in images**.  
- Layers include **convolutions, pooling, and fully connected layers**.

### 🔹 Applications
1. **Image classification** (e.g., cats vs. dogs).  
2. **Face recognition** (used in smartphones & security).  
3. **Medical imaging** (tumor detection in X-rays).  
4. **Object detection** (self-driving cars).  
5. **Satellite image analysis** (mapping & geospatial AI).  
6. **Robotics** (visual perception).  
7. **Video analysis** (action recognition).  

📚 [CS231n Guide](https://cs231n.github.io/convolutional-networks/)  
📚 [ELI5 CNN Guide](https://towardsdatascience.com/a-comprehensive-guide-to-convolutional-neural-networks-the-eli5-way-3bd2b1164a53?gi=e3a2416bba3d)  
📚 [7 CNN Applications](https://www.flatworldsolutions.com/data-science/articles/7-applications-of-convolutional-neural-networks.php)  

---

## 3. Recurrent Neural Networks (RNNs)

### 🔹 Overview
- RNNs handle **sequential/temporal data** (text, audio, time-series).  
- They maintain **hidden states** to remember context from earlier inputs.  
- Advanced variants like **LSTM** and **GRU** solve vanishing gradient issues.

### 🔹 Applications
1. **Text generation** (chatbots, auto-completion).  
2. **Sentiment analysis** (positive/negative/neutral tweets).  
3. **Speech recognition** (Siri, Alexa, Google Assistant).  
4. **Machine translation** (Google Translate).  
5. **Stock market prediction** (time-series forecasting).  
6. **Fraud detection** (detecting sequential anomalies).  
7. **Customer behavior prediction**.  
8. **Music composition & recommendation systems**.  

📚 [RNNs Explained](https://towardsdatascience.com/recurrent-neural-networks-d4642c9bc7ce?gi=eb8ecf2c9113)  
📚 [8 RNN Applications](https://theappsolutions.com/blog/development/recurrent-neural-networks/)  

---

## 4. CNN vs. RNN (Comparison)

| Feature   | CNN | RNN |
|-----------|-----|-----|
| Input     | Images, spatial data | Text, speech, sequences |
| Memory    | No temporal memory | Maintains temporal memory |
| Strength  | Feature extraction | Sequence modeling |
| Use Cases | Vision tasks | Language & time-series tasks |

---

## 5. Conclusion
- **CNNs** excel in image recognition, object detection, and vision-related tasks.  
- **RNNs** excel in text, audio, and sequential data modeling.  
- Modern AI often combines them:  
  - Example: **Video captioning** → CNN extracts image frames, RNN generates text captions.  

---

## 6. References
- [CS231n: CNNs](https://cs231n.github.io/convolutional-networks/)  
- [Comprehensive CNN Guide (ELI5)](https://towardsdatascience.com/a-comprehensive-guide-to-convolutional-neural-networks-the-eli5-way-3bd2b1164a53?gi=e3a2416bba3d)  
- [7 Applications of CNNs](https://www.flatworldsolutions.com/data-science/articles/7-applications-of-convolutional-neural-networks.php)  
- [RNNs Explained](https://towardsdatascience.com/recurrent-neural-networks-d4642c9bc7ce?gi=eb8ecf2c9113)  
- [8 Applications of RNNs](https://theappsolutions.com/blog/development/recurrent-neural-networks/)  
