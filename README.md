# Lab 8 · Monitor Inteligente de Ergonomía

Detecta la postura corporal en tiempo real con la cámara web y avisa cuando el usuario se encorva.

- Modelo de posturas entrenado con **Teachable Machine (PoseNet, 17 puntos clave)**: Postura Correcta, Mala Postura y Ausente.
- Semáforo (verde / ámbar / rojo), esqueleto en vivo y contador de alertas.
- Retos: alerta por voz con **SpeechSynthesis** y temporizador de 3 segundos antes de disparar la alerta.
- Todo se procesa en el navegador con **TensorFlow.js**: el video nunca sale del equipo.

**Autor:** Jesus Carlos Cumpally Alanoca (SIE7E) · Taller de Desarrollo de Aplicaciones con Machine Learning – Seminario IA 502 · SENATI
