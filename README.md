<?php
// Run this once after uploading. Then delete this file for security.
$host='localhost'; $user='root';
$pass=''; $db='jobportal';
$conn = new mysqli($host,$user,$pass);
if($conn->connect_error) die("Connection failed: ".$conn->connect_error);

$conn->query("CREATE DATABASE IF NOT EXISTS $db CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci");
$conn->select_db($db);

// create tables
$tables = [];
$tables[] = "CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role ENUM('admin','employer','jobseeker') DEFAULT 'jobseeker',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB";

$tables[] = "CREATE TABLE IF NOT EXISTS jobs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    company_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    location VARCHAR(150),
    salary VARCHAR(100),
    skills VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (company_id) REFERENCES users(id) ON DELETE CASCADE
) ENGINE=InnoDB";

$tables[] = "CREATE TABLE IF NOT EXISTS applications (
    id INT AUTO_INCREMENT PRIMARY KEY,
    job_id INT NOT NULL,
    user_id INT NOT NULL,
    cover_letter TEXT,
    applied_on TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (job_id) REFERENCES jobs(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
) ENGINE=InnoDB";

foreach($tables as $t) {
    if(!$conn->query($t)) echo "Error creating table: ". $conn->error . "<br>";
}

// create default admin if not exists
$admin_email = 'admin@example.com';
$admin_pass = 'Admin@123';

$stmt = $conn->prepare("SELECT id FROM users WHERE email = ?");
$stmt->bind_param('s', $admin_email);
$stmt->execute();
$stmt->store_result();

if($stmt->num_rows == 0) {
    $hash = password_hash($admin_pass, PASSWORD_DEFAULT);

    $stmt2 = $conn->prepare("INSERT INTO users (name, email, password, role) VALUES (?,?,?,?)");
    $name = 'Administrator';
    $role = 'admin';
    $stmt2->bind_param('ssss', $name, $admin_email, $hash, $role);
    $stmt2->execute();
}

echo "Database setup successful!";
?>
