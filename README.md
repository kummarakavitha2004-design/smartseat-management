<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Seating by Kavitha</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; background-color: #f4f4f9; padding: 20px; }
        h1 { color: #333; }
        .container { display: flex; flex-direction: column; align-items: center; margin-top: 20px; }
        .seating-grid { display: grid; grid-template-columns: repeat(5, 50px); gap: 10px; margin-bottom: 20px; }
        .seat { width: 50px; height: 50px; background-color: #4CAF50; color: white; display: flex; justify-content: center; align-items: center; border-radius: 5px; cursor: pointer; font-weight: bold; }
        .seat.occupied { background-color: #f44336; cursor: not-allowed; }
        .seat.selected { background-color: #2196F3; }
        .legend { display: flex; gap: 15px; margin-bottom: 20px; font-size: 14px;}
        .legend-item { display: flex; align-items: center; gap: 5px; }
        .box { width: 20px; height: 20px; border-radius: 3px; }
        .green { background-color: #4CAF50; }
        .red { background-color: #f44336; }
        .blue { background-color: #2196F3; }
        .info { margin: 15px 0; font-size: 18px; font-weight: bold; background: #fff; padding: 10px 20px; border-radius: 8px; box-shadow: 0px 2px 5px rgba(0,0,0,0.1); }
        .btn-group { display: flex; gap: 10px; margin-top: 10px; }
        button { padding: 10px 20px; font-size: 16px; color: white; border: none; border-radius: 5px; cursor: pointer; font-weight: bold; }
        .btn-book { background-color: #000; }
        .btn-book:hover { background-color: #444; }
        .btn-cancel { background-color: #ff9800; }
        .btn-cancel:hover { background-color: #e68a00; }
        #message { margin-top: 15px; font-weight: bold; font-size: 16px; }
    </style>
</head>
<body>

    <h1>Smart Seat Management by Kavitha</h1>
    <p>Seat Price: <b>₹150</b> | Please select your seats below:</p>

    <div class="container">
        <div class="legend">
            <div class="legend-item"><div class="box green"></div> Available</div>
            <div class="legend-item"><div class="box red"></div> Occupied</div>
            <div class="legend-item"><div class="box blue"></div> Selected</div>
        </div>

        <div class="seating-grid" id="seat-grid">
            <!-- Seats will be generated here -->
        </div>

        <div class="info">
            Selected Seats: <span id="count" style="color:#2196F3;">0</span> | 
            Total Price: <span style="color:#4CAF50;">₹<span id="total">0</span></span>
        </div>

        <div class="btn-group">
            <button class="btn-book" onclick="bookSeats()">Book Tickets</button>
            <button class="btn-cancel" onclick="cancelTickets()">Cancel My Tickets</button>
        </div>
        
        <p id="message"></p>
    </div>

    <script>
        const grid = document.getElementById('seat-grid');
        const countDisplay = document.getElementById('count');
        const totalDisplay = document.getElementById('total');
        const messageDisplay = document.getElementById('message');
        const ticketPrice = 150;
        const totalSeats = 25; 
        let myBookedSeats = []; // Array to track your booked seats

        // Code to generate seats
        for (let i = 1; i <= totalSeats; i++) {
            const seat = document.createElement('div');
            seat.classList.add('seat');
            seat.innerText = i;
            
            // Randomly marking some seats as occupied for demo purposes
            if (Math.random() < 0.3) {
                seat.classList.add('occupied');
            }
            
            seat.addEventListener('click', () => {
                if (!seat.classList.contains('occupied')) {
                    seat.classList.toggle('selected');
                    updateTotal();
                }
            });
            
            grid.appendChild(seat);
        }

        // Function to update seat count and total price
        function updateTotal() {
            const selectedSeats = document.querySelectorAll('.seat.selected');
            const selectedCount = selectedSeats.length;
            countDisplay.innerText = selectedCount;
            totalDisplay.innerText = selectedCount * ticketPrice;
        }

        // Function to book selected seats
        function bookSeats() {
            const selectedSeats = document.querySelectorAll('.seat.selected');
            if (selectedSeats.length === 0) {
                messageDisplay.innerText = "Please select at least one seat to book.";
                message
                
        
            

            
