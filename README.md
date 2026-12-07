# Ex09 Event Registration Web Application
## Date:07-12-2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:

index.html

~~~
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="offscript-event" ><div class="status-bar" ><div class="text-wrapper" >9:41</div>
<img class="device-indicators" src="img/device-indicators.svg" /></div>
<div class="event-navigation" ><div class="vector-wrapper" ><img class="vector" src="img/vector-3.svg" /></div>
<div class="div" >Event details</div>
<div class="vector-wrapper" ><img class="img" src="img/vector-5.svg" /></div></div>
<div class="event-overview" ><div class="div-2" ><div class="div-3" ><div class="text-wrapper-2" >OFFSCRIPT</div>
<div class="text-wrapper-3" >2027</div></div>
<div class="go-beyond-the" >Go beyond<br/>the ordinary.</div>
<div class="div-3" ><div class="a-gathering-for" >A gathering for<br/>creative minds.</div>
<div class="in-person-badge" ><div class="text-wrapper-4" >IN PERSON</div></div></div></div>
<div class="date-and-location" ><div class="div-4" ><div class="div-5" ><div class="img-wrapper" ><img class="vector-2" src="img/vector-2.svg" /></div>
<div class="text-wrapper-5" >DATE &amp; TIME</div></div>
<div class="text-wrapper-6" >Sat, May 15, 2027</div>
<p class="text-wrapper-7" >9:00 AM – 6:00 PM</p></div>
<div class="div-4" ><div class="div-5" ><div class="img-wrapper" ><img class="vector-3" src="img/vector-4.svg" /></div>
<div class="text-wrapper-5" >LOCATION</div></div>
<div class="text-wrapper-6" >Fort Mason Center</div>
<div class="text-wrapper-7" >San Francisco, CA</div></div></div>
<div class="about-the-event" ><div class="text-wrapper-8" >Good people. Bold ideas.</div>
<p class="a-day-of-inspiring" >A day of inspiring talks, hands-on workshops, and connections that go beyond the small talk.</p></div>
<div class="selected-general" ><div class="ticket-price-row" ><div class="vector-wrapper" ><img class="vector-4" src="img/vector.svg" /></div>
<div class="text-wrapper-9" >General admission</div>
<div class="text-wrapper-10" >$49</div></div>
<p class="all-talks-workshops" >All talks, workshops &amp; a little inspiration to go.</p></div></div>
<div class="registration-action" ><div class="price-and-register" ><div class="total-price" ><div class="text-wrapper-11" >$49.00</div>
<div class="text-wrapper-12" >per person · USD</div></div>
<div class="register-now-button" ><div class="text-wrapper-13" >Register now</div>
<div class="vector-wrapper" ><img class="vector-5" src="img/image.svg" /></div></div></div>
<p class="p" >Your next great connection starts here.</p></div></div>
</body>
</html>


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="offscript-attendee" ><div class="status-bar" ><div class="text-wrapper" >9:41</div>
<img class="device-indicators" src="img/device-indicators.svg" /></div>
<div class="registration" ><div class="vector-wrapper" ><img class="vector" src="img/image.svg" /></div>
<div class="div" >Registration</div>
<div class="vector-wrapper" ><img class="img" src="img/vector.svg" /></div></div>
<div class="attendee-details" ><div class="div-2" ><div class="checkout-progress" ><div class="element-YOUR-DETAILS" >01&nbsp;&nbsp;YOUR DETAILS</div>
<div class="text-wrapper-2" >—</div>
<div class="element-PAYMENT" >02&nbsp;&nbsp;PAYMENT</div></div>
<div class="text-wrapper-3" >Save your spot.</div>
<p class="p" >A few details, then you’re one step closer.</p></div>
<div class="event-and-ticket" ><div class="event-summary-text" ><div class="text-wrapper-4" >OFFSCRIPT 2027</div>
<p class="text-wrapper-5" >May 15 · San Francisco</p></div>
<div class="ticket-quantity" ><div class="text-wrapper-6" >1 ticket</div></div></div>
<div class="attendee-information" ><div class="form-heading" ><div class="text-wrapper-7" >Your information</div>
<div class="text-wrapper-2" >* Required</div></div>
<div class="div-2" ><div class="text-wrapper-8" >Full name *</div>
<div class="div-3" ><div class="img-wrapper" ><img class="vector-2" src="img/vector-2.svg" /></div>
<div class="text-wrapper-9" >Enter your full name</div></div></div>
<div class="div-2" ><div class="text-wrapper-8" >Email address *</div>
<div class="div-3" ><div class="img-wrapper" ><img class="vector-3" src="img/vector-5.svg" /></div>
<div class="text-wrapper-9" >you@example.com</div></div></div>
<div class="div-2" ><div class="text-wrapper-8" >Company / organization (optional)</div>
<div class="div-3" ><div class="img-wrapper" ><img class="vector-2" src="img/vector-4.svg" /></div>
<div class="text-wrapper-9" >Where do you work?</div></div></div></div>
<div class="event-updates" ><div class="unchecked-event" ></div>
<p class="keep-me-in-the-loop" >Keep me in the loop about future Offscript events. (Optional)</p></div></div>
<div class="continue-to-payment" ><div class="order-total-and" ><div class="order-total" ><div class="text-wrapper-10" >$49.00</div>
<div class="text-wrapper-11" >1 × General admission</div></div>
<button class="continue-button" ><div class="text-wrapper-12" >Continue</div>
<div class="vector-wrapper" ><img class="vector-4" src="img/vector-3.svg" /></div></button></div>
<p class="text-wrapper-13" >Next: payment · You won’t be charged yet</p></div></div>
</body>
</html>


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="offscript-booking" ><div class="status-bar" ><div class="text-wrapper" >9:41</div>
<img class="device-indicators" src="img/device-indicators.svg" /></div>
<div class="confirmation" ><div class="div" >OFFSCRIPT</div>
<div class="text-wrapper-2" >Done</div></div>
<div class="booking-confirmation" ><div class="booking-success" ><div class="success-check" ><div class="booking-confirmed" ><img class="vector" src="img/image.svg" /></div></div>
<div class="your-booking-is" >Your booking<br/>is confirmed!</div>
<p class="p" >You’re in. We can’t wait to see you there.</p></div>
<div class="confirmed-event" ><div class="ticket-event-header" ><div class="div-2" ><div class="text-wrapper-3" >OFFSCRIPT 2027</div>
<p class="text-wrapper-4" >A gathering for creative minds.</p></div>
<div class="paid-booking-status" ><div class="text-wrapper-5" >PAID</div></div></div>
<div class="ticket-details" ><div class="div-3" ><div class="vector-wrapper" ><img class="img" src="img/vector-2.svg" /></div>
<div class="div-4" ><div class="text-wrapper-6" >Saturday, May 15, 2027</div>
<p class="text-wrapper-7" >9:00 AM – 6:00 PM</p></div></div>
<div class="div-3" ><div class="vector-wrapper" ><img class="vector-2" src="img/vector-3.svg" /></div>
<div class="div-4" ><div class="text-wrapper-6" >Fort Mason Center</div>
<div class="text-wrapper-7" >San Francisco, CA</div></div></div>
<div class="ticket-quantity-and" ><div class="div-4" ><div class="text-wrapper-8" >1 × General admission</div>
<div class="text-wrapper-9" >Booking #OFF-270515-084</div></div>
<div class="amount-paid" ><div class="text-wrapper-10" >$49.00</div>
<div class="text-wrapper-11" >Paid · USD</div></div></div></div></div>
<div class="email-confirmation" ><div class="vector-wrapper" ><img class="vector-3" src="img/vector-5.svg" /></div>
<div class="div-2" ><div class="text-wrapper-6" >Check your inbox</div>
<p class="your-ticket-and" >Your ticket and receipt have been sent to the email you registered with.</p></div></div></div>
<div class="ticket-next-steps" ><div class="view-ticket-button" ><div class="vector-wrapper" ><img class="vector-4" src="img/vector-4.svg" /></div>
<div class="text-wrapper-12" >View ticket</div></div>
<div class="add-to-calendar" ><div class="add-event-to" ><img class="vector-5" src="img/vector.svg" /></div>
<div class="text-wrapper-13" >Add to calendar</div></div></div></div>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="offscript-booking" ><div class="status-bar" ><div class="text-wrapper" >9:41</div>
<img class="device-indicators" src="img/device-indicators.svg" /></div>
<div class="confirmation" ><div class="div" >OFFSCRIPT</div>
<div class="text-wrapper-2" >Done</div></div>
<div class="booking-confirmation" ><div class="booking-success" ><div class="success-check" ><div class="booking
<div class="your-booking-is" >Your booking<br/>is confirmed!</div>
<p class="p" >You’re in. We can’t wait to see you there.</p></div>
<div class="confirmed-event" ><div class="ticket-event-header" ><div class="div-2" ><div class="text-wrapper-3"
<p class="text-wrapper-4" >A gathering for creative minds.</p></div>
<div class="paid-booking-status" ><div class="text-wrapper-5" >PAID</div></div></div>
<div class="ticket-details" ><div class="div-3" ><div class="vector-wrapper" ><img class="img" src="img/vector-2
<div class="div-4" ><div class="text-wrapper-6" >Saturday, May 15, 2027</div>
<p class="text-wrapper-7" >9:00 AM – 6:00 PM</p></div></div>
<div class="div-3" ><div class="vector-wrapper" ><img class="vector-2" src="img/vector-3.svg" /></div>
<div class="div-4" ><div class="text-wrapper-6" >Fort Mason Center</div>
<div class="text-wrapper-7" >San Francisco, CA</div></div></div>
<div class="ticket-quantity-and" ><div class="div-4" ><div class="text-wrapper-8" >1 × General admission</div>
<div class="text-wrapper-9" >Booking #OFF-270515-084</div></div>
<div class="amount-paid" ><div class="text-wrapper-10" >$49.00</div>
<div class="text-wrapper-11" >Paid · USD</div></div></div></div></div>
<div class="email-confirmation" ><div class="vector-wrapper" ><img class="vector-3" src="img/vector-5.svg" /></d
<div class="div-2" ><div class="text-wrapper-6" >Check your inbox</div>
<p class="your-ticket-and" >Your ticket and receipt have been sent to the email you registered with.</p></div></
<div class="ticket-next-steps" ><div class="view-ticket-button" ><div class="vector-wrapper" ><img class="vector
<div class="text-wrapper-12" >View ticket</div></div>
<div class="add-to-calendar" ><div class="add-event-to" ><img class="vector-5" src="img/vector.svg" /></div>
<div class="text-wrapper-13" >Add to calendar</div></div></div></div>
</body>
</html>


globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
 -webkit-font-smoothing: antialiased;
 box-sizing: border-box;
}
html,
body {
 margin: 0px;
 min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
 outline: 2px solid #4a90e2 !important;
 outline: -webkit-focus-ring-color auto 5px !important;
}
a {
 text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCr
@font-face {
 font-family: "Inter-SemiBold";
 src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossO
@font-face {
 font-family: "Inter-Bold";
 src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCros
@font-face {
 font-family: "Inter-Medium";
 src: local("Inter-Medium");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCro
@font-face {
 font-family: "Inter-Regular";
 src: local("Inter-Regular");
}

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
 -webkit-font-smoothing: antialiased;
 box-sizing: border-box;
}
html,
body {
 margin: 0px;
 min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
 outline: 2px solid #4a90e2 !important;
 outline: -webkit-focus-ring-color auto 5px !important;
}
a {
 text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCr
@font-face {
 font-family: "Inter-SemiBold";
 src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossO
@font-face {
 font-family: "Inter-Bold";
 src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCro
@font-face {
 font-family: "Inter-Regular";
 src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCros
@font-face {
 font-family: "Inter-Medium";
 src: local("Inter-Medium");
}


@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
 -webkit-font-smoothing: antialiased;
 box-sizing: border-box;
}
html,
body {
 margin: 0px;
 min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
 outline: 2px solid #4a90e2 !important;
 outline: -webkit-focus-ring-color auto 5px !important;
}
a {
 text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCr
@font-face {
 font-family: "Inter-SemiBold";
 src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossO
@font-face {
 font-family: "Inter-Bold";
 src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCro
@font-face {
 font-family: "Inter-Regular";
 src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCros
@font-face {
 font-family: "Inter-Medium";
 src: local("Inter-Medium");
}


style.css

ffscript-event {
 display: flex;
 flex-direction: column;
 min-height: 100vh;
 align-items: flex-start;
 position: relative;
 background-color: #f8f7f2;
}
.offscript-event .status-bar {
 display: flex;
 width: 414px;
 height: 28px;
 align-items: center;
 justify-content: space-between;
 padding: 0px 25px;
 position: relative;
}
.offscript-event .text-wrapper {
 position: relative;
 width: fit-content;
 font-family: "Inter-SemiBold", Helvetica;
 font-weight: 600;
 color: #222326;
 font-size: 12px;
 letter-spacing: 0;
 line-height: 16.2px;
 white-space: nowrap;
}
.offscript-event .device-indicators {
 position: relative;
 flex: 0 0 auto;
}
.offscript-event .event-navigation {
 display: flex;
 width: 414px;
 height: 56px;
 align-items: center;
 padding: 0px 24px;
 position: relative;
}
.offscript-event .vector-wrapper {
 position: relative;
 width: 20px;
 height: 20px;
}

.offscript-attendee .continue-button {
 all: unset;
 box-sizing: border-box;
 display: flex;
 height: 52px;
 align-items: center;
 justify-content: space-between;
 padding: 0px 18px;
 position: relative;
 flex: 1;
 flex-grow: 1;
 background-color: #5032b8;
 border-radius: 12px;
 overflow: hidden;
}
.offscript-attendee .text-wrapper-12 {
 position: relative;
 width: fit-content;
 font-family: "Inter-SemiBold", Helvetica;
 font-weight: 600;
 color: #ffffff;
 font-size: 15px;
 letter-spacing: 0;
 line-height: 20.3px;
 white-space: nowrap;
}
.offscript-attendee .vector-4 {
 position: absolute;
 width: 87.83%;
 height: 79.50%;
 top: 20.50%;
 left: 12.17%;
}
.offscript-attendee .text-wrapper-13 {
 position: relative;
 align-self: stretch;
 font-family: "Inter-Regular", Helvetica;
 font-weight: 400;
 color: #6b6c70;
 font-size: 10px;
 text-align: center;
 letter-spacing: 0;
 line-height: 13.5px;
}


.offscript-booking {
 display: flex;
 flex-direction: column;
 align-items: flex-start;
 position: relative;
 background-color: #f8f7f2;
}
.offscript-booking .status-bar {
 display: flex;
 height: 28px;
 align-items: center;
 justify-content: space-between;
 padding: 0px 25px;
 position: relative;
 align-self: stretch;
 width: 100%;
}
.offscript-booking .text-wrapper {
 position: relative;
 width: fit-content;
 font-family: "Inter-SemiBold", Helvetica;
 font-weight: 600;
 color: #222326;
 font-size: 12px;
 letter-spacing: 0;
 line-height: 16.2px;
 white-space: nowrap;
}
.offscript-booking .device-indicators {
 position: relative;
 flex: 0 0 auto;
}
.offscript-booking .confirmation {
 display: flex;
 height: 56px;
 align-items: center;
 padding: 0px 24px;
 position: relative;
 align-self: stretch;
 width: 100%;
}


~~~





## OUTPUT:


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
