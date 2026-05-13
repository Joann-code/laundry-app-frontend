# Lauvdry - Laundry App Frontend Prototype

<img width="1919" height="1074" alt="image" src="https://github.com/user-attachments/assets/3998d22f-6c3d-4eb2-b534-eab7d746b504" />
<img width="1919" height="1073" alt="image" src="https://github.com/user-attachments/assets/7bccb710-016f-494d-8497-dd5f7ee4847a" />
<img width="1919" height="1080" alt="image" src="https://github.com/user-attachments/assets/f066ae0e-4b06-4da3-ac25-cf3cb00e4c78" />
<img width="1919" height="1080" alt="image" src="https://github.com/user-attachments/assets/f3bef806-12f5-4b56-b80d-ab2938cc8c19" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/7c02a37f-1796-44d0-b215-ad97e9743d8b" />


## Project Description
Lauvdry is a responsive web interface for a premium laundry service. This project is built purely using a client-side approach to demonstrate dynamic state management, 
a simple authentication system, and a seamless ordering flow without relying on an external backend or databasel.

## Key Features
* *Simulated Authentication*  : Sign up and login system utilizing LocalStorage. Order and history data are uniquely isolated based on the user email.
* *Dynamic Dashboard*         : Displays active order status in real-time with calculated estimated completion, along with recent order history.
* *Interactive Ordering Flow* : Step-by-step service selection, logistics options featuring a built-in dynamic calendar, and payment method selection using interactive modals.
* *Automatic Calculation*     : Instant price calculation based on the estimated clothing weight and selected service type.
* *Responsive Design*         : Built with Tailwind CSS to ensure an ergonomic layout and smooth navigation across both mobile and desktop devices.

## Technologies Used
* HTML5
* Tailwind CSS (via CDN)
* Vanilla JavaScript
* Material Symbols (Google Fonts)
* LocalStorage API for state data management

## Getting Started / How to Use
Since this project is fully client-side, you do not need to install any backend dependencies or run a local server to test it.

1. Clone this repository or download the files to your local machine.

2. Open the index.html file in any modern web browser.

3. Authentication Required: You must be logged in to access the dashboard and place an order.

4. Creating an Account: If you do not have an account, navigate to the login page and select the sign-up option to register a new account. Your credentials and session data will be temporarily saved in your browsers LocalStorage.

5. Placing an Order: Once logged in, explore the ordering page to select services, pick drop-off/pickup dates, and see the dynamic calculations and modals in action.

## About the Project
This project demonstrates flexibility in web development, proving the ability to translate business logic into a clean, functional, and fully interactive user interface without the need for heavy JavaScript frameworks.
