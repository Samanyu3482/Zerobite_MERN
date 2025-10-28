# ZeroBite

### Where No Bite Gets Wasted

---

## Overview

**ZeroBite** is a food donation platform that connects surplus food with those who need it most. By bridging the gap between food donors and recipients, we're fighting hunger and combating climate change by reducing food waste and CO₂ emissions.

### The Problem

- 1.3 billion tons of food is wasted globally every year
- Food waste contributes to 8-10% of global greenhouse gas emissions
- Meanwhile, millions go hungry every day

### Our Solution

ZeroBite creates a seamless ecosystem where:
- Donors can list fresh, unused food
- Recipients (individuals, groups, or organizations) can claim donations
- Volunteers can deliver food to those in need
- Everyone can see the environmental impact they're making

---

## Features

### For Donors
- Easy Food Listing → Post details about available food with descriptions, quantity, and pickup times
- Real-time Notifications → Get notified when someone claims your donation
- Impact Dashboard → See how much food you've saved and CO₂ emissions prevented

### For Recipients
- Browse Donations → Search and filter available food by location, type, and quantity
- Quick Claiming → Accept food donations with a single click
- Flexible Categories → Whether you're an individual, group, or organization—everyone is welcome

### For Volunteers
- Delivery Coordination → Sign up to deliver food from donors to recipients
- Route Optimization → Get smart delivery routes (coming soon)
- Community Impact → Track your contribution to reducing food waste

### Analytics and Impact
- CO₂ Emission Tracker → Real-time visualization of carbon emissions saved
- Food Waste Statistics → See collective impact metrics
- Leaderboards → Celebrate top donors and volunteers
- Environmental Impact → Understand your contribution to sustainability

---

## Tech Stack

### Backend
- Node.js → Runtime environment
- Express.js → Web application framework
- MongoDB → NoSQL database for data persistence
- Mongoose → MongoDB object modeling

### Frontend
- EJS → Templating engine for dynamic HTML
- CSS3 → Styling and responsive design
- JavaScript → Client-side interactivity

### Additional Tools
- bcrypt → Password hashing
- JWT → Authentication tokens
- dotenv → Environment variable management

---

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/zerobite.git
cd zerobite
```

**2. Install dependencies**
```bash
npm install
```

**3. Set up environment variables**

Create a `.env` file in the root directory:
```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
JWT_SECRET=your_jwt_secret
NODE_ENV=development
```

**4. Start MongoDB**

Make sure MongoDB is running locally or use MongoDB Atlas

**5. Run the application**
```bash
# Development mode
npm run dev

# Production mode
npm start
```

**6. Access the application**

Open your browser and navigate to `http://localhost:3000`

---

## Usage

### Getting Started

**Step 1: Sign Up / Login**
- Create an account as a donor, recipient, or volunteer
- Complete your profile with necessary details

**Step 2: Donate Food**
- Click on "Donate Food"
- Fill in food details (type, quantity, expiry time)
- Add pickup location and time
- Submit your donation

**Step 3: Claim Food**
- Browse available donations
- Filter by location, food type, or date
- Click "Claim" on donations you want to receive
- Coordinate pickup or delivery

**Step 4: Volunteer to Deliver**
- View pending deliveries in your area
- Accept delivery requests
- Complete deliveries and mark them as done

**Step 5: Track Your Impact**
- Visit the dashboard to see your statistics
- View CO₂ emissions saved
- Check your contribution to food waste reduction

---

## Environmental Impact

### By Using ZeroBite, You're Contributing To:

- Reduced CO₂ Emissions → Every kg of food saved prevents approximately 2.5 kg of CO₂ emissions
- Less Landfill Waste → Food waste reduction means less methane production
- Sustainable Communities → Building a culture of sharing and sustainability
- Social Good → Ensuring food reaches those who need it most

---

## Future Enhancements

- React.js frontend migration for enhanced UX
- Mobile application (React Native)
- AI-powered food expiry predictions
- Integration with restaurants and grocery stores
- Gamification features and rewards system
- Multi-language support
- SMS notifications for users without internet
- Advanced analytics with data visualization
- Blockchain-based donation tracking

---

## Contributing

We welcome contributions from the community! Here's how you can help:

**1. Fork the repository**

**2. Create a feature branch**
```bash
git checkout -b feature/AmazingFeature
```

**3. Commit your changes**
```bash
git commit -m 'Add some AmazingFeature'
```

**4. Push to the branch**
```bash
git push origin feature/AmazingFeature
```

**5. Open a Pull Request**

### Contribution Guidelines
- Follow existing code style and conventions
- Write clear commit messages
- Add comments for complex logic
- Update documentation as needed
- Test your changes thoroughly

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---



---

## Contact and Support

- Issues → GitHub Issues
- Discussions → GitHub Discussions
- Email → gautamsamanyu3482@gmail.com
---

## Acknowledgments

- Thanks to all contributors who help make ZeroBite better
- Inspired by the global fight against food waste
- Built for communities, by the community

---

**Together, we can ensure no bite gets wasted**

Made for a sustainable future
