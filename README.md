# 🌍 TravelMate – Smart Java Travel Booking System

TravelMate is a **Core Java console-based travel booking system** designed to simulate real-world travel reservation workflows.  
It includes **user/admin modules**, **dynamic fare calculation**, **surge pricing**, **GST computation**, **rescheduling**, and **database persistence using MySQL (JDBC)**.

This project demonstrates strong skills in **Core Java, OOP, JDBC, exception handling, collections, and real-time business logic design**.

---

## 🚀 Features

### 👤 User Module
- User Registration & Login  
- Book a Journey  
- View Bookings  
- Reschedule Existing Bookings  
- Cancel Tickets  
- Automatic Fare Calculation  
- Weekend Surge (20%)  
- GST on Fare (5% weekday / 18% weekend)

### 🛠️ Admin Module
- Admin Login  
- Add/Register Admin  
- Lock/Unlock User Accounts  
- View All Users  
- View All Bookings  

### 💰 Fare Calculation Logic
| Condition | Rule |
|----------|------|
| Base Fare | ₹10 per km |
| Weekend Surge | +20% (Sat/Sun) |
| Weekday GST | 5% |
| Weekend GST | 18% |
| Final Fare | Base + Surge + GST |

---

## 🗃️ Database Schema (MySQL)

