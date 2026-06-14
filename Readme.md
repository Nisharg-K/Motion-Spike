// PROJECT: MotionSpike - Dual Player Game and Exercise Controller

// What this project does:
// - Two players use XIAO boards with sensors to track their movements and heart rate.
// - Movements control games like Dino Jump or exercises like push-ups.
// - Data from both players is sent wirelessly to an ESP32 acting as the master.
// - ESP32 receives data and sends it to a laptop for processing and game control.

// Hardware used:
// - 2 x Seed XIAO (one for each player)
// - 1 x ESP32 (master, connected to laptop)
// - MPU6050 sensor (for motion tracking)
// - MAX30102 sensor (for heart rate and blood oxygen)
// - Magnetometer (for compass direction)

// How it works:
// - Each XIAO connects to ESP32 via WiFi UDP.
// - Player XIAOs send accelerometer data, heart rate sensor data, and magnetometer heading.
// - ESP32 receives this data and displays it on Serial Monitor.
// - Python programs on laptop use this data for jump detection, push-ups, and game control.

// Files:
// - xiao_player0.ino : Code for Player 1 device
// - xiao_player1.ino : Code for Player 2 device
// - esp32_master.ino : Code for ESP32 master to receive and display data

// WiFi settings:
// - SSID: Master
// - Password: 12345678
// - ESP32 IP: 192.168.4.1
// - UDP Port: 12345

// How to run:
// 1) Upload xiao_player0.ino to Player 1 XIAO
// 2) Upload xiao_player1.ino to Player 2 XIAO
// 3) Upload esp32_master.ino to ESP32
// 4) Power all devices
// 5) ESP32 will start WiFi and listen for data
// 6) Open Serial Monitor on ESP32 (115200 baud)
// 7) Run your Python game or exercise program on laptop

// Sample data received on ESP32:
// Format: playerID, ax, ay, az, red, ir, heading
// Example: 0,35,48,65,37000,29000,165
// Meaning: Player 0, acceleration X=35, Y=48, Z=65,
//          MAX30102 red=37000, IR=29000, magnetometer heading=165 degrees

// Future improvements:
// - Add more gesture recognition (punch, squat, etc.)
// - Upload data to cloud for tracking progress
// - Add more interactive games and exercise modes
