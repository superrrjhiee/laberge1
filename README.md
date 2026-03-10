<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome to LaBerge Agency</title>
    <style>
        :root {
            --farmers-navy: #1C428B;
            --farmers-red: #E11631;
            --farmers-light-blue: #A6C3E9;
            --warm-bg: #fdfdfd;
        }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin: 0; padding: 0; background-color: var(--warm-bg); color: #333; line-height: 1.6; }
        header, footer { background-color: var(--farmers-navy); color: white; text-align: center; padding: 20px 0; }
        .banner-logo { max-width: 250px; height: auto; }
        .container { max-width: 1000px; margin: auto; padding: 40px 20px; }
        h1, h2 { color: var(--farmers-navy); border-bottom: 2px solid var(--farmers-light-blue); padding-bottom: 10px; }
        
        /* Meet the Team Section */
        .team-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 25px; margin-top: 30px; }
        .team-card { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); text-align: center; border-top: 5px solid var(--farmers-red); }
        .portrait-placeholder { width: 120px; height: 120px; background: #eee; border-radius: 50%; margin: 0 auto 15px; border: 3px solid var(--farmers-light-blue); display: flex; align-items: center; justify-content: center; font-size: 12px; color: #888; }
        
        /* Navigation Links */
        .nav-btn { display: inline-block; background: var(--farmers-red); color: white; padding: 12px 25px; text-decoration: none; border-radius: 5px; font-weight: bold; margin-top: 20px; transition: 0.3s; }
        .nav-btn:hover { background: #b01226; }
        
        /* Contact Section */
        .contact-box { background: var(--farmers-light-blue); padding: 20px; border-radius: 8px; margin-top: 20px; color: var(--farmers-navy); }
        .contact-box a { color: var(--farmers-navy); font-weight: bold; }

        /* Discount Page Styles */
        .discount-card { background: white; padding: 15px; margin-bottom: 15px; border-left: 5px solid var(--farmers-navy); box-shadow: 2px 2px 5px rgba(0,0,0,0.05); }
    </style>
</head>
<body>

    <!-- Header Banner -->
    <header>
        <img src="https://upload.wikimedia.org" alt="Farmers Insurance Logo" class="banner-logo">
    </header>

    <!-- Page 1: Welcome -->
    <div id="home" class="container">
        <section>
            <h1>Welcome to the Family!</h1>
            <p>Hello! We are thrilled to have you as a new customer at <strong>LaBerge Agency</strong>. Choosing an insurance partner is a big decision, and our Tacoma-based team is honored to protect what matters most to you. We're here to make insurance simple and friendly.</p>
        </section>

        <section>
            <h2>Meet the Team</h2>
            <div class="team-grid">
                <div class="team-card"><div class="portrait-placeholder">Photo</div><strong>Steve LaBerge</strong><p>Agency Owner: Leading our mission to provide top-tier protection to Tacoma.</p></div>
                <div class="team-card"><div class="portrait-placeholder">Photo</div><strong>Holley Sisemore</strong><p>Office Manager: Ensuring smooth operations and prompt client service.</p></div>
                <div class="team-card"><div class="portrait-placeholder) ">Photo</div><strong>Amanda Young</strong><p>Account Manager: Your expert for policy updates and coverage reviews.</p></div>
                <div class="team-card"><div class="portrait-placeholder">Photo</div><strong>Robyn Bosch</strong><p>Sales Producer: Crafting custom packages for the best value.</p></div>
                <div class="team-card"><div class="portrait-placeholder">Photo</div><strong>Alexis Ekis</strong><p>Sales Producer: Helping new clients find the perfect insurance solutions.</p></div>
                <div class="team-card"><div class="portrait-placeholder">Photo</div><strong>Jay-ar Añonuevo</strong><p>Office Staff/CSR: Supporting your billing and administrative needs.</p></div>
            </div>
        </section>

        <section>
            <h2>What Happens Next?</h2>
            <ul>
                <li><strong>Policy Documents:</strong> Keep an eye out for your official welcome packet in the mail.</li>
                <li><strong>Online Access:</strong> Visit our <a href="https://agents.farmers.com" target="_blank">Official Agent Page</a> to manage your account.</li>
                <li><strong>Save More:</strong> Check out our <a href="#discounts" onclick="showDiscounts()">Discount Guide</a> below to lower your premium.</li>
            </ul>
        </section>

        <section>
            <h2>Contact Us</h2>
            <div class="contact-box">
                <p><strong>Phone:</strong> (253) 661-2000</p>
                <p><strong>Email:</strong> <a href="mailto:slaberge@farmersagent.com">slaberge@farmersagent.com</a></p>
                <p><strong>Address:</strong> 2102 N Pearl St Ste. C108, Tacoma WA, 98406</p>
            </div>
        </section>
        
        <center><button class="nav-btn" onclick="showDiscounts()">View Ways to Lower Your Premium &rarr;</button></center>
    </div>

    <!-- Page 2: Discounts (Hidden by default for single-page feel) -->
    <div id="discounts" class="container" style="display:none;">
        <h1>Maximize Your Savings</h1>
        <p>At LaBerge Agency, we want to ensure you are getting every discount you qualify for. Here is how you can lower your premium today:</p>

        <div class="discount-card">
            <h3>🏠 Bundling (Home & Auto)</h3>
            <p>Combining your home and auto insurance is the fastest way to save. You may qualify for a multi-line discount by having both policies with Farmers.</p>
        </div>

        <div class="discount-card">
            <h3>💳 Auto Pay & Paperless</h3>
            <p>Sign up for <strong>EFT (Electronic Funds Transfer)</strong> and <strong>Paperless Billing</strong>. Not only does this save time, but it also removes monthly installment fees and adds a recurring discount.</p>
        </div>

        <div class="discount-card">
            <h3>📱 Signal® App Discount</h3>
            <p>Download the Farmers Signal app to monitor your safe driving habits. You get an initial discount just for signing up and can earn higher rewards for focused driving.</p>
        </div>

        <center><button class="nav-btn" onclick="showHome()">&larr; Back to Welcome Page</button></center>
    </div>

    <!-- Footer Banner -->
    <footer>
        <img src="https://upload.wikimedia.org" alt="Farmers Insurance Logo" class="banner-logo">
        <p>&copy; 2024 LaBerge Agency - Tacoma, WA</p>
    </footer>

    <script>
        function showDiscounts() {
            document.getElementById('home').style.display = 'none';
            document.getElementById('discounts').style.display = 'block';
            window.scrollTo(0,0);
        }
        function showHome() {
            document.getElementById('discounts').style.display = 'none';
            document.getElementById('home').style.display = 'block';
            window.scrollTo(0,0);
        }
    </script>
</body>
</html>
# laberge1
