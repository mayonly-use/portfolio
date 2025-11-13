# EmailJS Setup Guide

To enable email functionality for the contact form, you need to configure EmailJS. Follow these steps:

## Step 1: Create an EmailJS Account

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Sign up for a free account (free tier allows 200 emails/month)

## Step 2: Add Email Service

1. In your EmailJS dashboard, go to **Email Services**
2. Click **Add New Service**
3. Choose your email provider (Gmail, Outlook, etc.)
4. Follow the setup instructions
5. **Copy your Service ID** (you'll need this)

## Step 3: Create Email Template

1. Go to **Email Templates** in your dashboard
2. Click **Create New Template**
3. Use this template structure:

**Template Name:** Contact Form

**Subject:** New Contact from Portfolio: {{subject}}

**Content:**
```
Hello Arsath,

You have received a new contact form submission from your portfolio website.

Inquiry Type: {{inquiry_type}}
Name: {{from_name}}
Email: {{from_email}}
Subject: {{subject}}

Message:
{{message}}

---
Sent at: {{timestamp}}
```

4. **Copy your Template ID** (you'll need this)

## Step 4: Get Your Public Key

1. Go to **Account** → **General**
2. Find your **Public Key**
3. **Copy your Public Key**

## Step 5: Update the Code

Open `js/main.js` and replace these values (around line 171-173):

```javascript
const EMAILJS_SERVICE_ID = 'YOUR_SERVICE_ID'; // Replace with your EmailJS service ID
const EMAILJS_TEMPLATE_ID = 'YOUR_TEMPLATE_ID'; // Replace with your EmailJS template ID
const EMAILJS_PUBLIC_KEY = 'YOUR_PUBLIC_KEY'; // Replace with your EmailJS public key
```

For example:
```javascript
const EMAILJS_SERVICE_ID = 'service_abc123';
const EMAILJS_TEMPLATE_ID = 'template_xyz789';
const EMAILJS_PUBLIC_KEY = 'abcdefghijklmnop';
```

## Step 6: Test

1. Open your portfolio website
2. Go to the Contact section
3. Fill out and submit the form
4. Check your email inbox for the message

## Troubleshooting

- **Email not sending?** Check the browser console for error messages
- **Service ID/Template ID not found?** Make sure you copied the correct IDs from your EmailJS dashboard
- **Public Key error?** Verify your public key is correct in the Account settings

## Security Note

The public key is safe to use in client-side code. EmailJS handles the security on their end. However, for production, consider:
- Setting up domain restrictions in EmailJS settings
- Using environment variables if you move to a build system
- Implementing rate limiting on the server side

## Free Tier Limits

- 200 emails per month
- Perfect for personal portfolios
- Upgrade if you need more

For more information, visit: [EmailJS Documentation](https://www.emailjs.com/docs/)

