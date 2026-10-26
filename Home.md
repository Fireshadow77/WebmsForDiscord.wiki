quick test


import time
import socket
import brickpi3

# Configure BrickPi3 and Sensors
BP = brickpi3.BrickPi3()
# NXT Light Sensor (returns raw or reflected light values)
BP.set_sensor_type(BP.PORT_1, BP.SENSOR_TYPE.NXT_LIGHT_ON)
# NXT Ultrasonic Sensor (returns distance in cm)
BP.set_sensor_type(BP.PORT_2, BP.SENSOR_TYPE.NXT_ULTRASONIC)

# Network Configuration
MACBOOK_IP = "192.168.1.X"  # 👈 Replace with your MacBook's local IP address
PORT = 5005

print(f"Connecting to MacBook at {MACBOOK_IP}:{PORT}...")
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
try:
    sock.connect((MACBOOK_IP, PORT))
    print("Connected successfully!")
    
    while True:
        try:
            # Read Sensor Data
            # Note: BrickPi3 takes a brief moment to initialize sensors; catch TypeErrors
            light_val = BP.get_sensor(BP.PORT_1)
            distance_cm = BP.get_sensor(BP.PORT_2)
            
            # Format payload: "light_value,distance_cm"
            payload = f"{light_val},{distance_cm}\n"
            sock.sendall(payload.encode('utf-8'))
            
            print(f"Sent -> Light: {light_val}, Distance: {distance_cm} cm")
            time.sleep(0.1) # Stream at ~10Hz
            
        except brickpi3.SensorError:
            # Sensor not ready yet
            time.sleep(0.1)
            continue

except KeyboardInterrupt:
    print("\nShutting down stream.")
finally:
    sock.close()
    BP.reset_all()

