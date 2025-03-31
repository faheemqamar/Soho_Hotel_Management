
# Soho Hotel - Hotel Booking Website

Soho Hotel is a hotel booking website designed to support diverse booking scenarios. Users can book a hotel by filling in booking details such as name, email, phone, address, hotel choice, room type, and pricing. This website ensures a seamless and flexible booking experience.

---

## Table of Contents
1. [UI Screenshots](#ui-screenshots)
2. [Getting Started](#getting-started)
   - [Prerequisites](#prerequisites)
3. [Run with Docker](#run-with-docker)
4. [Key Commands Reference](#key-commands-reference)
   - [Without Docker Compose](#without-docker-compose)
5. [Features](#features)
6. [Booking Workflow](#booking-workflow)
7. [Additional Information](#additional-information)
   - [Booking Details](#booking-details)
   - [Booking Results](#booking-results)
   - [Time Frozen Information](#time-frozen-information)
8. [Deployment](#deployment)
9. [Run Prompt Generation Script](#run-prompt-generation-script)
10. [Usage](#usage)
11. [Testing](#testing)

---

## UI Screenshots

### Room Listing Page
![Room Listing](public/homess1.png)

### Room Details Page
![Details Page](public/hotel-images/2.png)

### Booking Page
![Booking Page](public/hotel-images/3.png)

---

## Project Overview

The main goal of the Soho Hotel website is to provide a seamless booking experience for users. Here's how the booking flow works:

1. Users browse available hotels and rooms on the website.
2. They select a hotel, choose a room type, and enter booking details (name, email, phone, address, etc.).
3. Users review the summary of their booking, including pricing and other details.
4. Upon confirmation, the booking is saved, and the user receives a confirmation.

## Features

1. **User-Friendly Booking Process**: Simplified hotel booking with an intuitive interface.  
2. **Flexible Room Selection**: Browse and choose from various room types and amenities.  
3. **Real-Time Data Handling**: Dynamically captures and stores booking details.  
4. **Customizable Booking Options**: Filter hotels based on preferences like room type and location.  
5. **Responsive Design**: Fully optimized for desktops, tablets, and mobile devices.  
6. **Docker Support**: Quick setup and deployment using Docker and Docker Compose.  
7. **Prompt Generation Script**: Generates custom booking scenarios for testing.  
8. **Error-Free Workflow**: Validates user inputs to ensure accurate bookings.  
9. **Live Booking Tracking**: Tracks live booking data in the browser console.  
10. **Built-In Discounts**: Displays dynamic pricing with discounts and final cost.  
11. **Secure Payment Options**: Supports detailed payment information with pay-later features.  
12. **Room and Hotel Ratings**: Shows hotel ratings and additional booking details.  

---

## **Tech Stack**

- **Frontend**: React.js
- **State Management**: Local Storage APIs
- **Styling**: Tailwind CSS
- **Backend Simulation**: JSON data

---

## **Project Setup and Installation**

### **Steps to Run Locally**

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Wombat-Offline-Website/soho-hotel.git
   ```
2. **Navigate to the Project Directory**:
   ```bash
   cd soho-hotel
   ```
3. **Install Dependencies**:
   ```bash
   npm install
   ```
4. **Run the Application**:
   ```bash
   npm start
   ```

---

## **Working with Docker**

### **Docker Intallation**

- Install docker from [Docker](https://www.docker.com/products/docker-desktop/)

### **Build and Run Without Docker Compose**

1. **Build the Docker Image**:
   ```bash
   docker buildx build --platform=linux/amd64 -f ./Dockerfile -t soho-hotel . --load
   ```

2. **Run the Docker Container**:
   ```bash
   docker run -p 3000:80 soho-hotel
   ```

3. **Access the Application**:
   Open your browser and go to [http://localhost:3000](http://localhost:3000).

4. **Check the Running Container**:
   ```bash
   docker ps
   ```

5. **Stop the Container**:
   ```bash
   docker stop <container_id>
   ```

6. **Remove the Container**:
   ```bash
   docker rm <container_id>
   ```

---

## Additional Information

### Booking Details

Users can provide the following information during booking:
- **Name**: The user's full name.
- **Email**: The user's email address.
- **Phone**: The user's phone number.
- **Street**: Street address for billing or reservation.
- **City**: City for the user’s stay.
- **Zip**: Zip code for the location.
- **Hotel**: Hotel choice for the booking.
- **Room Type**: The type of room selected (e.g., Luxury, Suite).
- **Price**: The total price of the booking.

### Notes on Frozen Date and Time

The application is frozen in time `check_in_date`:`01-01-2024` to `check_out_date`:`05-01-2024`. Any selected date reflects this baseline for consistent testing and demonstration. 

The application stores this information in `window.currentBookingInfo`.

---
### **window.currentBookingInfo**

Tracks active booking data dynamically. Example structure:
```json
{
    "bookingDetails": {
        "check_in_date": "01-01-2024",
        "check_out_date": "05-01-2024",
        "roomType": "",
        "guest": "",
        "hotel": {
            "id": "",
            "name": "",
            "roomType": "",
            "address": "",
            "offer": "",
            "price": "",
            "discount": "",
            "serviceFee": ""
        }
    },
    "userDetails": {
        "name": "",
        "email": "",
        "phone": ""
    },
    "paymentDetails": {
        "price": "",
        "discount": "",
        "priceAfterDiscount": ""
    },
    "isFinalPage": false
}
```

### **window.bookingResults**

Stores completed booking history for reference. Example structure:


```json
[
   {
    "bookingDetails": {
        "booking_id": "ee34476d-a194-42f7-124-d574b1915545",
        "check_in_date": "05-01-2025",
        "check_out_date": "11-01-2025",
        "guest": 3,
        "roomType": "Dormitory",
        "hotel": {
            "id": 124,
            "name": "The Ritz-Carlton",
            "address": "404 8th Ave, New York, NY 10001",
            "price": 1831,
            "offer": "Breakfast Included",
            "discount": 20,
            "serviceFee": 220
        }
    },
    "paymentDetails": {
        "price": "1831",
        "discount": "20",
        "priceAfterDiscount": "1811"
    },
    "userDetails": {
        "name": "Charlotte Clark",
        "email": "user6622@mail.com",
        "phone": "1164597669"
    }
}
]
```

## Deployment

Use Docker to deploy the application by following the steps outlined in the Docker section.

---

## **Run Prompt Generation Script**

### **Setting Up a Virtual Environment**

1. **Navigate to the Project Directory**:
   ```bash
   cd soho-hotel
   ```

2. **Create a Virtual Environment**:
   ```bash
   python -m venv venv
   ```

3. **Activate the Virtual Environment**:
   - **Windows**:
     ```bash
     venv\Scripts\activate
     ```
   - **macOS/Linux**:
     ```bash
     source venv/bin/activate
     ```

4. **Run the Script**:
   ```bash
   python generate_prompts.py -n 20 -o booking_prompts.json
   ```

5. **Deactivate the Virtual Environment**:
   ```bash
   deactivate
   ```

### Generate Booking Prompts
Use the script to generate random sample prompts:
```bash
python generate_prompts.py -n 20 -o generated_results.json
```
- `-n`: Number of prompts to generate.
- `-o`: Output file name.

#### **Example Generated Result**

```json
[
    {
        "prompt": "I want to confirm a booking for a Dormitory room at The Ritz-Carlton in Chelsea, at 404 8th Ave, New York, NY 10001. It's for 3 people from January 05, 2025 to January 11, 2025. My contact details are Charlotte Clark, 1164597669, user6622@mail.com.",
        "bookingDetails": {
            "booking_id": "ee34476d-a194-42f7-124-d574b1915545",
            "check_in_date": "05-01-2025",
            "check_out_date": "11-01-2025",
            "guest": 3,
            "roomType": "Dormitory",
            "hotel": {
                "id": 124,
                "name": "The Ritz-Carlton",
                "address": "404 8th Ave, New York, NY 10001",
                "price": 1831,
                "offer": "Breakfast Included",
                "discount": 20,
                "serviceFee": 220
            },
            "paymentDetails": {
                "price": "1831",
                "discount": "20",
                "priceAfterDiscount": "1811"
            },
            "userDetails": {
                "name": "Charlotte Clark",
                "email": "user6622@mail.com",
                "phone": "1164597669"
            }
        }
    }
]

```

---

## Usage

### Booking a Room
1. Select a hotel and room type.
2. Enter booking details and confirm.
3. Check `window.bookingResults` for completed bookings.

---

## Testing

To test the booking flow:
- Check `window.currentBookingInfo` in the browser console for live booking details.
- Inspect `window.bookingResults` for completed bookings.

---
\n<!-- commit-marker 001 2025-01-02T04:35:59Z -->
\n<!-- commit-marker 002 2025-01-02T10:49:23Z -->
\n<!-- commit-marker 003 2025-01-02T13:58:06Z -->
\n<!-- commit-marker 004 2025-01-03T14:39:24Z -->
\n<!-- commit-marker 005 2025-01-04T02:37:41Z -->
\n<!-- commit-marker 006 2025-01-04T20:12:24Z -->
\n<!-- commit-marker 007 2025-01-05T03:06:09Z -->
\n<!-- commit-marker 008 2025-01-05T08:07:19Z -->
\n<!-- commit-marker 009 2025-01-05T14:44:27Z -->
\n<!-- commit-marker 010 2025-01-05T17:29:32Z -->
\n<!-- commit-marker 011 2025-01-06T03:58:57Z -->
\n<!-- commit-marker 012 2025-01-06T09:50:12Z -->
\n<!-- commit-marker 013 2025-01-06T13:06:37Z -->
\n<!-- commit-marker 014 2025-01-06T13:36:55Z -->
\n<!-- commit-marker 015 2025-01-07T07:22:11Z -->
\n<!-- commit-marker 016 2025-01-07T15:38:32Z -->
\n<!-- commit-marker 017 2025-01-07T19:24:55Z -->
\n<!-- commit-marker 018 2025-01-07T20:45:36Z -->
\n<!-- commit-marker 019 2025-01-08T01:16:35Z -->
\n<!-- commit-marker 020 2025-01-08T12:47:19Z -->
\n<!-- commit-marker 021 2025-01-08T15:29:56Z -->
\n<!-- commit-marker 022 2025-01-08T17:48:26Z -->
\n<!-- commit-marker 023 2025-01-08T18:29:52Z -->
\n<!-- commit-marker 024 2025-01-08T21:31:49Z -->
\n<!-- commit-marker 025 2025-01-09T01:55:00Z -->
\n<!-- commit-marker 026 2025-01-09T15:40:32Z -->
\n<!-- commit-marker 027 2025-01-09T16:27:41Z -->
\n<!-- commit-marker 028 2025-01-09T23:44:02Z -->
\n<!-- commit-marker 029 2025-01-10T06:31:08Z -->
\n<!-- commit-marker 030 2025-01-10T09:14:17Z -->
\n<!-- commit-marker 031 2025-01-11T08:20:43Z -->
\n<!-- commit-marker 032 2025-01-12T07:19:14Z -->
\n<!-- commit-marker 033 2025-01-13T16:49:30Z -->
\n<!-- commit-marker 034 2025-01-15T06:15:03Z -->
\n<!-- commit-marker 035 2025-01-16T20:30:05Z -->
\n<!-- commit-marker 036 2025-01-17T04:47:05Z -->
\n<!-- commit-marker 037 2025-01-17T15:45:16Z -->
\n<!-- commit-marker 038 2025-01-17T17:41:42Z -->
\n<!-- commit-marker 039 2025-01-17T20:37:04Z -->
\n<!-- commit-marker 040 2025-01-17T22:39:03Z -->
\n<!-- commit-marker 041 2025-01-18T03:25:56Z -->
\n<!-- commit-marker 042 2025-01-18T14:14:49Z -->
\n<!-- commit-marker 043 2025-01-18T18:49:46Z -->
\n<!-- commit-marker 044 2025-01-19T14:13:56Z -->
\n<!-- commit-marker 045 2025-01-19T14:33:29Z -->
\n<!-- commit-marker 046 2025-01-21T06:30:41Z -->
\n<!-- commit-marker 047 2025-01-22T08:04:58Z -->
\n<!-- commit-marker 048 2025-01-22T10:06:00Z -->
\n<!-- commit-marker 049 2025-01-22T16:37:05Z -->
\n<!-- commit-marker 050 2025-01-23T05:39:00Z -->
\n<!-- commit-marker 051 2025-01-23T07:31:49Z -->
\n<!-- commit-marker 052 2025-01-23T09:54:21Z -->
\n<!-- commit-marker 053 2025-01-23T17:49:18Z -->
\n<!-- commit-marker 054 2025-01-23T23:35:31Z -->
\n<!-- commit-marker 055 2025-01-24T13:07:53Z -->
\n<!-- commit-marker 056 2025-01-25T01:19:51Z -->
\n<!-- commit-marker 057 2025-01-25T08:06:59Z -->
\n<!-- commit-marker 058 2025-01-25T16:27:05Z -->
\n<!-- commit-marker 059 2025-01-25T20:12:14Z -->
\n<!-- commit-marker 060 2025-01-25T23:20:24Z -->
\n<!-- commit-marker 061 2025-01-26T03:20:39Z -->
\n<!-- commit-marker 062 2025-01-26T06:40:15Z -->
\n<!-- commit-marker 063 2025-01-26T07:13:38Z -->
\n<!-- commit-marker 064 2025-01-27T15:49:29Z -->
\n<!-- commit-marker 065 2025-01-28T01:50:03Z -->
\n<!-- commit-marker 066 2025-01-28T08:17:27Z -->
\n<!-- commit-marker 067 2025-01-29T03:53:17Z -->
\n<!-- commit-marker 068 2025-01-29T10:59:44Z -->
\n<!-- commit-marker 069 2025-01-29T12:25:30Z -->
\n<!-- commit-marker 070 2025-01-31T08:51:49Z -->
\n<!-- commit-marker 071 2025-01-31T20:20:15Z -->
\n<!-- commit-marker 072 2025-01-31T21:22:35Z -->
\n<!-- commit-marker 073 2025-02-01T08:15:30Z -->
\n<!-- commit-marker 074 2025-02-01T22:55:58Z -->
\n<!-- commit-marker 075 2025-02-02T02:06:48Z -->
\n<!-- commit-marker 076 2025-02-02T08:49:40Z -->
\n<!-- commit-marker 077 2025-02-02T11:25:47Z -->
\n<!-- commit-marker 078 2025-02-02T14:39:12Z -->
\n<!-- commit-marker 079 2025-02-03T01:06:38Z -->
\n<!-- commit-marker 080 2025-02-03T04:48:11Z -->
\n<!-- commit-marker 081 2025-02-03T10:45:34Z -->
\n<!-- commit-marker 082 2025-02-03T14:44:53Z -->
\n<!-- commit-marker 083 2025-02-03T15:22:05Z -->
\n<!-- commit-marker 084 2025-02-03T19:18:48Z -->
\n<!-- commit-marker 085 2025-02-03T22:32:46Z -->
\n<!-- commit-marker 086 2025-02-04T11:47:45Z -->
\n<!-- commit-marker 087 2025-02-05T20:05:32Z -->
\n<!-- commit-marker 088 2025-02-06T06:13:23Z -->
\n<!-- commit-marker 089 2025-02-06T12:22:55Z -->
\n<!-- commit-marker 090 2025-02-06T12:58:47Z -->
\n<!-- commit-marker 091 2025-02-06T22:21:41Z -->
\n<!-- commit-marker 092 2025-02-07T16:24:05Z -->
\n<!-- commit-marker 093 2025-02-07T17:35:53Z -->
\n<!-- commit-marker 094 2025-02-08T07:35:16Z -->
\n<!-- commit-marker 095 2025-02-08T16:08:34Z -->
\n<!-- commit-marker 096 2025-02-08T21:19:22Z -->
\n<!-- commit-marker 097 2025-02-09T01:03:32Z -->
\n<!-- commit-marker 098 2025-02-09T07:32:25Z -->
\n<!-- commit-marker 099 2025-02-09T17:20:45Z -->
\n<!-- commit-marker 100 2025-02-09T23:48:03Z -->
\n<!-- commit-marker 101 2025-02-10T12:42:23Z -->
\n<!-- commit-marker 102 2025-02-10T17:07:26Z -->
\n<!-- commit-marker 103 2025-02-10T19:07:54Z -->
\n<!-- commit-marker 104 2025-02-11T04:43:48Z -->
\n<!-- commit-marker 105 2025-02-11T15:17:14Z -->
\n<!-- commit-marker 106 2025-02-11T17:05:29Z -->
\n<!-- commit-marker 107 2025-02-12T15:12:28Z -->
\n<!-- commit-marker 108 2025-02-13T04:27:38Z -->
\n<!-- commit-marker 109 2025-02-13T08:15:57Z -->
\n<!-- commit-marker 110 2025-02-13T13:53:54Z -->
\n<!-- commit-marker 111 2025-02-13T17:06:19Z -->
\n<!-- commit-marker 112 2025-02-13T21:54:41Z -->
\n<!-- commit-marker 113 2025-02-13T22:39:12Z -->
\n<!-- commit-marker 114 2025-02-14T04:15:31Z -->
\n<!-- commit-marker 115 2025-02-14T14:43:12Z -->
\n<!-- commit-marker 116 2025-02-14T18:54:25Z -->
\n<!-- commit-marker 117 2025-02-14T20:17:41Z -->
\n<!-- commit-marker 118 2025-02-15T08:43:46Z -->
\n<!-- commit-marker 119 2025-02-15T12:35:15Z -->
\n<!-- commit-marker 120 2025-02-15T14:44:17Z -->
\n<!-- commit-marker 121 2025-02-16T09:49:36Z -->
\n<!-- commit-marker 122 2025-02-16T23:05:30Z -->
\n<!-- commit-marker 123 2025-02-17T00:47:12Z -->
\n<!-- commit-marker 124 2025-02-17T21:06:59Z -->
\n<!-- commit-marker 125 2025-02-17T22:38:07Z -->
\n<!-- commit-marker 126 2025-02-18T01:56:32Z -->
\n<!-- commit-marker 127 2025-02-18T14:46:52Z -->
\n<!-- commit-marker 128 2025-02-18T21:47:10Z -->
\n<!-- commit-marker 129 2025-02-19T17:46:06Z -->
\n<!-- commit-marker 130 2025-02-20T02:05:07Z -->
\n<!-- commit-marker 131 2025-02-20T09:38:41Z -->
\n<!-- commit-marker 132 2025-02-20T10:05:38Z -->
\n<!-- commit-marker 133 2025-02-20T19:30:03Z -->
\n<!-- commit-marker 134 2025-02-21T07:38:21Z -->
\n<!-- commit-marker 135 2025-02-21T17:45:53Z -->
\n<!-- commit-marker 136 2025-02-21T20:29:05Z -->
\n<!-- commit-marker 137 2025-02-22T03:33:10Z -->
\n<!-- commit-marker 138 2025-02-22T20:20:57Z -->
\n<!-- commit-marker 139 2025-02-23T19:17:39Z -->
\n<!-- commit-marker 140 2025-02-25T06:18:13Z -->
\n<!-- commit-marker 141 2025-02-25T08:15:00Z -->
\n<!-- commit-marker 142 2025-02-25T16:21:27Z -->
\n<!-- commit-marker 143 2025-02-26T20:21:10Z -->
\n<!-- commit-marker 144 2025-02-27T08:00:28Z -->
\n<!-- commit-marker 145 2025-02-27T19:15:11Z -->
\n<!-- commit-marker 146 2025-02-28T01:48:40Z -->
\n<!-- commit-marker 147 2025-02-28T05:01:34Z -->
\n<!-- commit-marker 148 2025-02-28T06:21:09Z -->
\n<!-- commit-marker 149 2025-02-28T06:59:44Z -->
\n<!-- commit-marker 150 2025-02-28T21:48:06Z -->
\n<!-- commit-marker 151 2025-03-01T12:58:17Z -->
\n<!-- commit-marker 152 2025-03-01T18:21:21Z -->
\n<!-- commit-marker 153 2025-03-01T22:44:34Z -->
\n<!-- commit-marker 154 2025-03-02T12:23:12Z -->
\n<!-- commit-marker 155 2025-03-02T12:54:33Z -->
\n<!-- commit-marker 156 2025-03-02T16:38:50Z -->
\n<!-- commit-marker 157 2025-03-02T23:52:34Z -->
\n<!-- commit-marker 158 2025-03-03T11:28:21Z -->
\n<!-- commit-marker 159 2025-03-04T19:32:39Z -->
\n<!-- commit-marker 160 2025-03-05T16:46:29Z -->
\n<!-- commit-marker 161 2025-03-06T05:10:49Z -->
\n<!-- commit-marker 162 2025-03-06T06:51:22Z -->
\n<!-- commit-marker 163 2025-03-06T10:58:23Z -->
\n<!-- commit-marker 164 2025-03-06T11:02:28Z -->
\n<!-- commit-marker 165 2025-03-06T18:38:44Z -->
\n<!-- commit-marker 166 2025-03-06T19:31:33Z -->
\n<!-- commit-marker 167 2025-03-07T04:21:08Z -->
\n<!-- commit-marker 168 2025-03-07T05:36:33Z -->
\n<!-- commit-marker 169 2025-03-07T10:00:46Z -->
\n<!-- commit-marker 170 2025-03-08T08:30:34Z -->
\n<!-- commit-marker 171 2025-03-08T13:06:01Z -->
\n<!-- commit-marker 172 2025-03-09T01:45:18Z -->
\n<!-- commit-marker 173 2025-03-09T08:44:43Z -->
\n<!-- commit-marker 174 2025-03-09T12:14:37Z -->
\n<!-- commit-marker 175 2025-03-10T00:01:06Z -->
\n<!-- commit-marker 176 2025-03-10T06:13:18Z -->
\n<!-- commit-marker 177 2025-03-10T14:21:11Z -->
\n<!-- commit-marker 178 2025-03-10T20:27:56Z -->
\n<!-- commit-marker 179 2025-03-10T20:46:17Z -->
\n<!-- commit-marker 180 2025-03-11T13:25:54Z -->
\n<!-- commit-marker 181 2025-03-12T10:21:06Z -->
\n<!-- commit-marker 182 2025-03-12T19:15:24Z -->
\n<!-- commit-marker 183 2025-03-13T15:55:45Z -->
\n<!-- commit-marker 184 2025-03-14T00:02:04Z -->
\n<!-- commit-marker 185 2025-03-14T06:53:51Z -->
\n<!-- commit-marker 186 2025-03-14T13:14:17Z -->
\n<!-- commit-marker 187 2025-03-14T17:29:52Z -->
\n<!-- commit-marker 188 2025-03-14T19:03:56Z -->
\n<!-- commit-marker 189 2025-03-15T00:16:31Z -->
\n<!-- commit-marker 190 2025-03-15T20:29:00Z -->
\n<!-- commit-marker 191 2025-03-16T11:52:37Z -->
\n<!-- commit-marker 192 2025-03-16T13:24:23Z -->
\n<!-- commit-marker 193 2025-03-16T13:55:39Z -->
\n<!-- commit-marker 194 2025-03-16T21:29:54Z -->
\n<!-- commit-marker 195 2025-03-17T04:51:20Z -->
\n<!-- commit-marker 196 2025-03-17T15:13:15Z -->
\n<!-- commit-marker 197 2025-03-18T07:24:50Z -->
\n<!-- commit-marker 198 2025-03-18T19:54:54Z -->
\n<!-- commit-marker 199 2025-03-19T14:29:59Z -->
\n<!-- commit-marker 200 2025-03-20T02:09:38Z -->
\n<!-- commit-marker 201 2025-03-20T17:16:01Z -->
\n<!-- commit-marker 202 2025-03-20T18:46:46Z -->
\n<!-- commit-marker 203 2025-03-21T02:41:37Z -->
\n<!-- commit-marker 204 2025-03-21T08:13:14Z -->
\n<!-- commit-marker 205 2025-03-21T10:04:46Z -->
\n<!-- commit-marker 206 2025-03-21T14:03:47Z -->
\n<!-- commit-marker 207 2025-03-21T14:14:21Z -->
\n<!-- commit-marker 208 2025-03-22T01:24:32Z -->
\n<!-- commit-marker 209 2025-03-22T15:36:37Z -->
\n<!-- commit-marker 210 2025-03-22T15:46:51Z -->
\n<!-- commit-marker 211 2025-03-23T06:39:56Z -->
\n<!-- commit-marker 212 2025-03-23T18:34:09Z -->
\n<!-- commit-marker 213 2025-03-23T21:21:27Z -->
\n<!-- commit-marker 214 2025-03-24T18:33:51Z -->
\n<!-- commit-marker 215 2025-03-24T22:21:17Z -->
\n<!-- commit-marker 216 2025-03-25T08:48:06Z -->
\n<!-- commit-marker 217 2025-03-26T01:00:07Z -->
\n<!-- commit-marker 218 2025-03-26T22:11:34Z -->
\n<!-- commit-marker 219 2025-03-27T05:54:38Z -->
\n<!-- commit-marker 220 2025-03-27T20:06:36Z -->
\n<!-- commit-marker 221 2025-03-28T15:23:38Z -->
\n<!-- commit-marker 222 2025-03-28T23:13:09Z -->
\n<!-- commit-marker 223 2025-03-29T02:33:56Z -->
\n<!-- commit-marker 224 2025-03-29T11:26:12Z -->
\n<!-- commit-marker 225 2025-03-29T17:12:07Z -->
\n<!-- commit-marker 226 2025-03-29T23:37:54Z -->
\n<!-- commit-marker 227 2025-03-30T00:33:24Z -->
\n<!-- commit-marker 228 2025-03-30T14:27:33Z -->
\n<!-- commit-marker 229 2025-03-31T05:08:49Z -->
\n<!-- commit-marker 230 2025-03-31T11:21:18Z -->
