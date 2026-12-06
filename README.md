<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Donate & Donors List - मानव एवं जीव सेवा</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f4f7f6;
            color: #333;
        }

        header {
            background: #1e3c72;
            color: white;
            padding: 20px;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        header h1 {
            color: #ffd700;
            font-size: 1.8rem;
        }

        .container {
            max-width: 900px;
            margin: 25px auto;
            padding: 0 15px;
        }

        /* Stats Cards */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 15px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: white;
            padding: 20px;
            border-radius: 12px;
            text-align: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.06);
            border-top: 4px solid #1e3c72;
        }

        .stat-card h3 {
            font-size: 1rem;
            color: #666;
            margin-bottom: 8px;
        }

        .stat-card .amount {
            font-size: 1.8rem;
            font-weight: bold;
            color: #1e3c72;
        }

        /* Donation Box */
        .donate-box {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
            margin-bottom: 30px;
            text-align: center;
        }

        .donate-box h2 {
            color: #1e3c72;
            margin-bottom: 10px;
        }

        .upi-badge {
            display: inline-block;
            background: #e8f5e9;
            color: #2e7d32;
            padding: 10px 20px;
            border-radius: 8px;
            font-weight: bold;
            font-size: 1.1rem;
            margin: 15px 0;
            border: 1px dashed #2e7d32;
        }

        /* Donors List Table */
        .donors-section {
            background: white;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.08);
        }

        .donors-section h2 {
            color: #1e3c72;
            margin-bottom: 15px;
            border-bottom: 2px solid #f0f0f0;
            padding-bottom: 10px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }

        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid #eee;
        }

        th {
            background-color: #1e3c72;
            color: white;
        }

        tr:hover {
            background-color: #f9f9f9;
        }

        .badge-poor {
            background: #fff3e0;
            color: #e65100;
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: bold;
        }

        .badge-animal {
            background: #e3f2fd;
            color: #1565c0;
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: bold;
        }

        .amt-col {
            font-weight: bold;
            color: #2e7d32;
        }

        footer {
            text-align: center;
            padding: 20px;
            color: #777;
            font-size: 0.9rem;
            margin-top: 30px;
        }
    </style>
</head>
<body>

    <header>
        <h1>🤝 मानव एवं जीव सेवा ट्रस्ट 🐾</h1>
        <p>गरीबों और बेजुबान जानवरों की मदद के लिए पारदर्शी मंच</p>
    </header>

    <div class="container">
        
        <!-- कुल जमा राशि का हिसाब -->
        <div class="stats-grid">
            <div class="stat-card">
                <h3>कुल डोनेशन (Total Fund)</h3>
                <div class="amount" id="totalAmount">₹ 0</div>
            </div>
            <div class="stat-card" style="border-top-color: #e65100;">
                <h3>गरीबों की मदद के लिए</h3>
                <div class="amount" id="poorAmount" style="color: #e65100;">₹ 0</div>
            </div>
            <div class="stat-card" style="border-top-color: #1565c0;">
                <h3>जानवरों की मदद के लिए</h3>
                <div class="amount" id="animalAmount" style="color: #1565c0;">₹ 0</div>
            </div>
        </div>

        <!-- डोनेट करने का तरीका -->
        <div class="donate-box">
            <h2>आप भी इस नेक काम में जुड़ें</h2>
            <p>नीचे दिए गए UPI ID पर डोनेट करें। डोनेशन के बाद आपका नाम और राशि नीचे लिस्ट में जोड़ दी जाएगी।</p>
            <div class="upi-badge">UPI ID: yourname@upi (यहाँ अपना UPI डालें)</div>
            <p style="font-size: 0.9rem; color: #666;">नोट: पेमेंट करने के बाद स्क्रीनशॉट WhatsApp करें ताकि आपका नाम लिस्ट में अपडेट हो सके।</p>
        </div>

        <!-- डोनर्स की लिस्ट -->
        <div class="donors-section">
            <h2>🌟 हमारे दानदाताओं की सूची (Donors List)</h2>
            <table>
                <thead>
                    <tr>
                        <th>क्रम</th>
                        <th>नाम (Donor Name)</th>
                        <th>मदद का क्षेत्र</th>
                        <th>राशि (Amount)</th>
                        <th>तारीख</th>
                    </tr>
                </thead>
                <tbody id="donorsTableBody">
                    <!-- JavaScript से यहाँ लिस्ट अपने आप दिखेगी -->
                </tbody>
            </table>
        </div>

    </div>

    <footer>
        © 2026 मानव एवं जीव सेवा | 100% पारदर्शी डोनेशन प्लेटफॉर्म
    </footer>

    <script>
        // यहाँ आप नए डोनर्स का नाम, राशि और कैटेगरी जोड़ सकते हैं
        // category में "poor" (गरीबों के लिए) या "animal" (जानवरों के लिए) लिखें
        const donorsList = [
            { name: "राहुल शर्मा", category: "poor", amount: 500, date: "05 Dec 2026" },
            { name: "अमित वर्मा", category: "animal", amount: 1100, date: "05 Dec 2026" },
            { name: "प्रिया सिंह", category: "poor", amount: 251, date: "06 Dec 2026" },
            { name: "विकास कुमार", category: "animal", amount: 501, date: "06 Dec 2026" }
        ];

        const tableBody = document.getElementById("donorsTableBody");
        let total = 0, poorTotal = 0, animalTotal = 0;

        donorsList.forEach((donor, index) => {
            total += donor.amount;
            if (donor.category === "poor") poorTotal += donor.amount;
            if (donor.category === "animal") animalTotal += donor.amount;

            const badge = donor.category === "poor" 
                ? `<span class="badge-poor">गरीबों की मदद</span>` 
                : `<span class="badge-animal">जानवरों की मदद</span>`;

            const row = `
                <tr>
                    <td>${index + 1}</td>
                    <td><strong>${donor.name}</strong></td>
                    <td>${badge}</td>
                    <td class="amt-col">₹ ${donor.amount}</td>
                    <td>${donor.date}</td>
                </tr>
            `;
            tableBody.innerHTML += row;
        });

        // ऊपर के कार्ड्स में कुल राशि अपने आप अपडेट होगी
        document.getElementById("totalAmount").innerText = "₹ " + total;
        document.getElementById("poorAmount").innerText = "₹ " + poorTotal;
        document.getElementById("animalAmount").innerText = "₹ " + animalTotal;
    </script>

</body>
</html>
