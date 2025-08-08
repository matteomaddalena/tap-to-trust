# tap-to-trust

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Tap-to-Trust</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body { font-family: sans-serif; padding: 20px; max-width: 500px; margin: auto; }
        input, select, button { width: 100%; padding: 10px; margin: 5px 0; font-size: 16px; }
        button { background: #007bff; color: white; border: none; cursor: pointer; }
        button:hover { background: #0056b3; }
        #qr img { max-width: 100%; }
        .card { border: 2px solid #ccc; border-radius: 10px; padding: 20px; margin-top: 20px; }
    </style>
</head>
<body>
    <h1>Tap-to-Trust</h1>
    <form id="trustForm">
        <input type="text" id="name" placeholder="Full Name" required>
        <label><input type="checkbox" id="verified_identity"> Verified Identity</label>
        <select id="income_band" required>
            <option value="">Income Band</option>
            <option>€0–1k/mo</option>
            <option>€1–3k/mo</option>
            <option>€3–6k/mo</option>
            <option>€6k+/mo</option>
        </select>
        <select id="account_tenure" required>
            <option value="">Account Tenure</option>
            <option>< 6 months</option>
            <option>6–12 months</option>
            <option>12+ months</option>
        </select>
        <select id="reliability" required>
            <option value="">Reliability</option>
            <option>No NSF in last 6 months</option>
            <option>Some NSF in last 6 months</option>
        </select>
        <button type="submit">Generate QR</button>
    </form>
    <div id="qr"></div>
    <div id="cardDisplay" class="card" style="display:none;"></div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrious/4.0.2/qrious.min.js"></script>
    <script>
        document.getElementById('trustForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const name = document.getElementById('name').value;
            const verified = document.getElementById('verified_identity').checked;
            const income = document.getElementById('income_band').value;
            const tenure = document.getElementById('account_tenure').value;
            const reliability = document.getElementById('reliability').value;

            const cardData = { name, verified, income, tenure, reliability };
            const cardUrl = window.location.origin + window.location.pathname + '#' + encodeURIComponent(JSON.stringify(cardData));

            const qr = new QRious({
                value: cardUrl,
                size: 250
            });

            document.getElementById('qr').innerHTML = '<h2>Scan this QR</h2><img src="' + qr.toDataURL() + '">';
        });

        // If URL has hash, display card
        if (window.location.hash) {
            const data = JSON.parse(decodeURIComponent(window.location.hash.substring(1)));
            const cardDiv = document.getElementById('cardDisplay');
            cardDiv.innerHTML = `
                <p><b>Name:</b> ${data.name}</p>
                <p><b>Verified Identity:</b> ${data.verified ? '✅ Yes' : '❌ No'}</p>
                <p><b>Income Band:</b> ${data.income}</p>
                <p><b>Account Tenure:</b> ${data.tenure}</p>
                <p><b>Reliability:</b> ${data.reliability}</p>
            `;
            cardDiv.style.display = 'block';
            document.getElementById('trustForm').style.display = 'none';
        }
    </script>
</body>
</html>