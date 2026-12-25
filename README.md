# POV-Globe

This project is intended for the YWYS program at Hack Club, Voyage. A POV (Persistence of Vision) globe that creates a spinning LED display that creates a 3D spherical image, like a image of the Earth. For this project specifically, I wanted there to be a human interaction with the globe, so I decided to add a camera where the user can use their hands to explore the Earth. I want this globe to raise the awareness of the fragility and beauty of Earth, which hopefully spark people's interest with our world. 





# Parts (will organize a BOM later):


Adafruit DotStar Digital LED Strip - White 144 LED/m - 0.5 Meter - WHITE
https://www.adafruit.com/product/2329?srsltid=AY6E961kO6mMJJE_8BuzHqDb5XGcYd-nPnXNxuNRTynxJMGZxNKIzPE5


Seeed Studio XIAO ESP32-S3
https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html


Raspberry Pi Zero 2 W
https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/

Raspberry Pi Zero 2 W Camera 5MP OV5647 Webcam Module with 15cm FFC Dedicated Camera for Raspberry Pi Zero 2 W
https://www.aliexpress.us/item/3256804287635780.html?src=google&snps=y&src=google&albch=shopping&acnt=708-803-3821&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=UneMJZVf&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en3256804287635780&ds_e_product_merchant_id=5851713403&ds_e_product_country=US&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=20542171667&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=18545443176&gbraid=0AAAAAD6I-hG5jz5h18K1TnD-7m-Xc2784&gclid=Cj0KCQiAxbjZBhCtARIsAKOx9-6IXkO6K6UKCIh1x9EVo8wBYnxMwutzxNT4gqonsRk4EQ9sLmNLStsaAjGNEALw_wcB&gatewayAdapt=glo2usa 



# Logic: 
• 1000µF Electrolytic Capacitor (rated 6.3V, 10V, or 16V) wired across the LED strip's 5V and GND

•  A3144 Hall Effect Sensor + 10kΩ Resistor (required as a pull-up resistor on the A3144 signal pin).

• Through-Hole Slip Ring: 2-Wire (or 4-Wire) Capsule/Through-Hole Slip Ring rated for at least 5A (if using a 4-wire rated at 2A per wire, you can double up the wires—two for 5V, two for GND—to safely handle 4A+).



# Motor: 

• Motor: 5V Brushless DC (BLDC) Motor (rated around 900–1,500 RPM under load) OR a High-Torque Brushed DC Motor (e.g., 6V–12V geared/high-torque motor) paired with a PWM Motor Speed Controller.

• Note on BLDC motors: If you use a bare 3-phase BLDC motor, you will also need an ESC (Electronic Speed Controller) and a Servo Tester (or potentiometer) to set the speed. If it's an integrated 5V BLDC with a built-in driver (like a fan/pump motor), you just supply power and a PWM signal.
	
• Motor Battery: LiPo Battery Pack (e.g., a 2S 7.4V LiPo or 1S 3.7V LiPo depending on your exact motor's voltage rating) + Compatible LiPo Charger.

• Motor Power Switch: Toggle or Rocker Switch (rated for at least 5A) to safely turn the spinning motor on and off.

• Timing Trigger: Small Neodymium Magnet (glued to the stationary base so the spinning Hall Effect sensor passes within 2–3mm of it once per rotation)

