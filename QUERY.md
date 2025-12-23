CREATE TABLE Users (
user_id SERIAL PRIMARY KEY,
name VARCHAR (100) NOT NULL,
email VARCHAR (100) UNIQUE NOT NULL,
password VARCHAR (255) NOT NULL,
phone_number VARCHAR (20),
role VARCHAR (20)CHECk (role IN ('Admin','customer')))

CREATE TABLE Vehicles (
    vehicle_id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    type TEXT CHECK(type IN ('car', 'bike', 'truck')),
    model TEXT,
    registration_number TEXT UNIQUE NOT NULL,
    rental_price_per_day REAL,
    status TEXT CHECK(status IN ('available', 'rented', 'maintenance'))
);


CREATE TABLE Bookings (
    booking_id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    vehicle_id INTEGER,
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    booking_status TEXT CHECK(booking_status IN ('pending', 'confirmed', 'completed', 'cancelled')),
    total_cost REAL,
    FOREIGN KEY (user_id) REFERENCES Users(user_id),
    FOREIGN KEY (vehicle_id) REFERENCES Vehicles(vehicle_id)
);

INSERT INTO Users (name, email, password, role) VALUES 
('Robin hossen', 'robinhossen8428@gmail.com', 'robin123', 'customer'),
('Aman khan', 'aman12@gmail.com', 'aman123', 'Admin'),
('Karim Mia', 'karim@example.com', 'pass456', 'customer');

INSERT INTO Vehicles (name, type, registration_number, rental_price_per_day, status) VALUES 
('Toyota Corolla', 'car', 'DHK-123', 2500, 'available'),
('Yamaha R15', 'bike', 'DHK-456', 1000, 'available'),
('Tata Truck', 'truck', 'DHK-789', 5000, 'rented'),
('Honda Civic', 'car', 'DHK-000', 3000, 'available');

INSERT INTO Bookings (user_id, vehicle_id, start_date, end_date, booking_status, total_cost) VALUES 
(1, 1, '2023-12-01', '2023-12-03', 'confirmed', 5000),
(3, 1, '2023-12-05', '2023-12-07', 'completed', 5000),
(1, 1, '2023-12-10', '2023-12-12', 'pending', 5000);

SELECT b.booking_id, u.name AS customer_name, v.name AS vehicle_name, b.booking_status
FROM Bookings b
INNER JOIN Users u ON b.user_id = u.user_id
INNER JOIN Vehicles v ON b.vehicle_id = v.vehicle_id;

SELECT * FROM Vehicles V
WHERE  NOT EXISTS(SELECT 1 from Bookings b WHERE 
b.vehicle_id = v.vehicle_id
);

SELECT * FROM Vehicles 
WHERE type = 'car' AND status = 'available';
SELECT vehicle_id, COUNT(*) AS total_bookings
FROM Bookings
GROUP BY vehicle_id
HAVING COUNT(*) > 2;

SELECT sql FROM sqlite_master
WHERE type='table' AND name='Vehicles';



