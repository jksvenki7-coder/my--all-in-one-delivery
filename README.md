# my--all-in-one-delivery// App.js
import React, { useState } from "react";

const whatsappNumber = "8977143043";

const categories = {
  groceries: ["milk1.jpg", "meat1.jpg", "flowers1.jpg", "veg1.jpg", "rice1.jpg", "others1.jpg", "groundnuts1.jpg", "coriander1.jpg", "chickenMasala1.jpg", "coconutOil1.jpg"],
  food: ["pizza1.jpg", "burger1.jpg", "dessert1.jpg", "sweets1.jpg", "biryani1.jpg", "tiffin1.jpg", "icecream1.jpg", "meal1.jpg", "idlyRice1.jpg", "biriyani1.jpg"],
  medicines: ["med1.jpg", "med2.jpg", "med3.jpg", "med4.jpg", "med5.jpg", "med6.jpg", "med7.jpg", "med8.jpg", "med9.jpg", "med10.jpg"],
  others: ["other1.jpg", "other2.jpg", "other3.jpg", "other4.jpg", "other5.jpg", "other6.jpg", "other7.jpg", "other8.jpg", "other9.jpg", "other10.jpg"],
};

const App = () => {
  const [selectedCategory, setSelectedCategory] = useState("groceries");
  const [imageIndex, setImageIndex] = useState(0);
  const [order, setOrder] = useState({
    name: "",
    mobile: "",
    orderItem: "",
    deliveryAddress: "",
  });

  const handleOrderChange = (e) => {
    setOrder({ ...order, [e.target.name]: e.target.value });
  };

  const openGoogleMaps = () => {
    window.open("https://goo.gl/maps", "_blank");
  };

  // For camera open using file input type accept camera capture
  const openCamera = () => {
    document.getElementById("cameraInput").click();
  };

  const handleSubmitOrder = () => {
    const message = `Name: ${order.name}%0AMobile: ${order.mobile}%0AItem: ${order.orderItem}%0ADelivery Address: ${order.deliveryAddress}`;
    const whatsappUrl = `https://wa.me/${whatsappNumber}?text=${message}`;
    window.open(whatsappUrl, "_blank");
  };

  return (
    <div style={{ fontFamily: "Arial", backgroundColor: "white", color: "#00bfff", minHeight: "100vh", padding: 20 }}>
      <h1>E-commerce Website</h1>
      <nav style={{ marginBottom: 20 }}>
        <button onClick={() => setSelectedCategory("groceries")}>Groceries</button>
        <button onClick={() => setSelectedCategory("food")}>Food</button>
        <button onClick={() => setSelectedCategory("medicines")}>Medicines</button>
        <button onClick={() => setSelectedCategory("others")}>Others</button>
        <button onClick={openGoogleMaps} style={{ marginLeft: 10 }}>Open Google Maps</button>
        <button onClick={openCamera} style={{ marginLeft: 10 }}>Open Camera</button>
        <input type="file" accept="image/*" capture="environment" id="cameraInput" style={{ display: "none" }} onChange={(e) => {
          if(e.target.files.length>0) alert(`Captured: ${e.target.files[0].name}`);
        }} />
      </nav>

      <div style={{ marginBottom: 20 }}>
        <img
          src={`${selectedCategory}/${categories[selectedCategory][imageIndex]}`}
          alt="Selected"
          width="300"
          height="200"
          onClick={() => setImageIndex((prevIndex) => (prevIndex + 1) % 10)}
          style={{ cursor: "pointer" }}
          title="Click to next image"
        />
      </div>

      <div>
        <h3>Place your order</h3>
        <input
          type="text"
          placeholder="Name"
          name="name"
          value={order.name}
          onChange={handleOrderChange}
          style={{ marginBottom: 10, display: "block" }}
        />
        <input
          type="text"
          placeholder="Mobile Number"
          name="mobile"
          value={order.mobile}
          onChange={handleOrderChange}
          style={{ marginBottom: 10, display: "block" }}
        />
        <input
          type="text"
          placeholder="Order Items"
          name="orderItem"
          value={order.orderItem}
          onChange={handleOrderChange}
          style={{ marginBottom: 10, display: "block" }}
        />
        <input
          type="text"
          placeholder="Delivery Address"
          name="deliveryAddress"
          value={order.deliveryAddress}
          onChange={handleOrderChange}
          style={{ marginBottom: 10, display: "block" }}
        />
        <button onClick={handleSubmitOrder}>Order via WhatsApp</button>
      </div>
    </div>
  );
};

export default App;
