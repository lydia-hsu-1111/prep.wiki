Simple Autoencoder in TensorFlow/Keras
```python
import tensorflow as tf
from tensorflow.keras import layers, models
# Define the Autoencoder
def build_autoencoder(input_dim, hidden_dim):
input_layer = layers.Input(shape=(input_dim,))
# Encoder
encoded = layers.Dense(hidden_dim, activation=&#39;relu&#39;)(input_layer)
# Decoder
decoded = layers.Dense(input_dim, activation=&#39;sigmoid&#39;)(encoded) # Use
sigmoid if input is normalized
autoencoder = models.Model(inputs=input_layer, outputs=decoded)
autoencoder.compile(optimizer=&#39;adam&#39;, loss=&#39;mse&#39;)
return autoencoder
# Example usage
import numpy as np
# Sample data: 1000 samples, 64 features
X = np.random.rand(1000, 64).astype(np.float32)
# Build and train
autoencoder = build_autoencoder(input_dim=64, hidden_dim=32)
autoencoder.fit(X, X, epochs=20, batch_size=32, shuffle=True)
```