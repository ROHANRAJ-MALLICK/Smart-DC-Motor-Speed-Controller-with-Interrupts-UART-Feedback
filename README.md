# Smart-DC-Motor-Speed-Controller-with-Interrupts-UART-Feedback

Designed a wireless-enabled smart motor speed controller using ESP32, extending PWM-based speed control (5 discrete levels) with built-in WiFi connectivity for remote operation.

Developed a custom mobile app using MIT App Inventor to send speed commands wirelessly to the ESP32, enabling real-time control of motor speed via smartphone alongside physical push buttons.

Implemented interrupt-driven local controls (increase/decrease speed) in parallel with wireless commands, ensuring synchronized speed state between hardware buttons and the mobile app.

Integrated a 7-segment display and UART feedback to show live speed level locally and log status/debug messages, providing dual visibility (on-device + serial monitor).
