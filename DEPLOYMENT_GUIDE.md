# Admirable Souls - Deployment Guide

## Overview
This guide will help you deploy the Admirable Souls website to your HawkHost shared hosting account.

## Files Included

```
admirablesouls-site/
├── index.html              # Main landing page
├── donate.html             # Donation flow page
├── admin/
│   ├── login.html          # Admin login
│   └── dashboard.html      # Admin dashboard
├── donor/
│   ├── login.html          # Donor login
│   ├── register.html       # Donor registration
│   └── dashboard.html      # Donor dashboard
├── images/                 # All website images
│   ├── hero-child.jpg
│   ├── hero-study.jpg
│   ├── hero-reading.jpg
│   ├── goals-children.jpg
│   ├── help-child.jpg
│   ├── campaign-winter.jpg
│   ├── campaign-school.jpg
│   ├── campaign-mental.jpg
│   ├── campaign-job.jpg
│   ├── volunteer.jpg
│   └── success-story.jpg
└── DEPLOYMENT_GUIDE.md     # This file
```

## Default Credentials

### Admin Login
- **Email:** `admin@admirablesouls.site`
- **Password:** `Admin@2026!`

**IMPORTANT:** Change the admin password immediately after first login!

## Deployment Steps

### Step 1: Upload Files to HawkHost

1. **Log in to your HawkHost cPanel**
   - Go to your HawkHost account
   - Access cPanel

2. **Access File Manager**
   - Find and click on "File Manager" in cPanel
   - Navigate to `public_html` folder (or your domain folder)

3. **Upload Files**
   - Upload all files from the `admirablesouls-site` folder
   - Maintain the folder structure (admin/, donor/, images/)
   - Ensure `index.html` is in the root directory

### Alternative: Using FTP

If you prefer FTP:
1. Use an FTP client (FileZilla, Cyberduck, etc.)
2. Connect to your HawkHost server
3. Navigate to `public_html`
4. Upload all files maintaining the folder structure

### Step 2: Configure Domain

If using `admirablesouls.site`:
1. Ensure your domain is pointed to HawkHost nameservers
2. HawkHost nameservers are typically:
   - `ns1.hawkhost.com`
   - `ns2.hawkhost.com`

### Step 3: Test the Website

After uploading, visit:
- **Main site:** `https://admirablesouls.site`
- **Admin login:** `https://admirablesouls.site/admin/login.html`
- **Donor login:** `https://admirablesouls.site/donor/login.html`
- **Donation page:** `https://admirablesouls.site/donate.html`

## Features

### For Donors
1. **Guest Donations** - Anyone can donate without creating an account
2. **Donor Accounts** - Create an account to track donation history
3. **Multiple Payment Methods:**
   - Bank Transfer
   - PayPal
   - Bitcoin (BTC)
   - Ethereum (ETH)
   - USDT (TRC20)
   - USDC (ERC20)
4. **Recurring Donations** - Set up monthly donations
5. **Donation Purpose** - Choose where your donation goes

### For Admin
1. **Payment Method Management**
   - Toggle payment methods on/off
   - Edit payment details (bank accounts, crypto addresses, PayPal)
   - Add new payment methods
2. **Dashboard Statistics**
   - Total donations
   - Total donors
   - Total amount raised
   - Average donation
3. **Recent Donations View**

## How to Use

### Managing Payment Methods (Admin)

1. Log in to admin dashboard at `/admin/login.html`
2. Use default credentials (change immediately!)
3. Click on "Payment Methods" in the sidebar
4. Toggle switches to enable/disable methods
5. Click the edit icon to modify payment details
6. All changes are saved automatically to browser storage

### Making a Donation

1. Go to `/donate.html`
2. Select donation amount
3. Choose purpose
4. Add personal details (optional for guest donations)
5. Select payment method
6. Copy payment details and complete transfer
7. Click "I've Completed the Payment"

### Creating a Donor Account

1. Go to `/donor/register.html`
2. Fill in personal information
3. Create password
4. Submit form
5. Access dashboard at `/donor/dashboard.html`

## Customization

### Changing Admin Password

1. Open `admin/login.html` in a text editor
2. Find this section:
```javascript
if (email === 'admin@admirablesouls.site' && password === 'Admin@2026!') {
```
3. Change the email and password to your preferred credentials
4. Save and re-upload the file

### Changing Site Title/Logo

Edit `index.html` and update:
- Logo text in the navigation
- Site title in the `<title>` tag
- Meta description

### Adding/Editing Payment Methods

1. Log in as admin
2. Go to Payment Methods
3. Click "Add Method" or edit existing
4. Fill in the details
5. Save changes

## Data Storage

**Note:** This website uses browser localStorage for data persistence. This means:
- ✅ Data persists across sessions on the same browser
- ✅ No database setup required
- ✅ Works immediately after deployment
- ⚠️ Data is browser-specific (not shared across devices)
- ⚠️ Data can be cleared if user clears browser data

For production with persistent storage, you'll need to:
1. Set up a backend server
2. Connect to a MySQL database (use the provided `database/schema.sql`)
3. Implement server-side authentication

## Database Setup (For Future Enhancement)

If you want to add a real database later:

1. **Create MySQL Database in cPanel**
   - Go to "MySQL Database Wizard"
   - Create database: `admirablesouls`
   - Create user and password
   - Add user to database with all privileges

2. **Import Schema**
   - Go to "phpMyAdmin"
   - Select your database
   - Import the `database/schema.sql` file

3. **Update Connection**
   - Create a PHP config file with database credentials
   - Update admin/dashboard to use PHP/MySQL instead of localStorage

## Troubleshooting

### Images Not Loading
- Ensure all images are uploaded to `/images/` folder
- Check file permissions (should be 644)

### Admin Login Not Working
- Clear browser cache and cookies
- Check that `admin/login.html` was uploaded correctly

### Payment Methods Not Saving
- Ensure browser allows localStorage
- Try using a modern browser (Chrome, Firefox, Safari, Edge)

### Mobile Layout Issues
- The site is fully responsive
- Test on actual devices or use browser dev tools

## Security Considerations

1. **Change default admin password immediately**
2. **Use HTTPS** - Enable SSL in cPanel (usually free with Let's Encrypt)
3. **Regular backups** - Download your files periodically
4. **For production:** Implement server-side authentication and database

## Support

For issues or questions:
1. Check HawkHost knowledge base
2. Contact HawkHost support
3. Review browser console for JavaScript errors

## License

This website is created for Admirable Souls non-profit organization.

---

**Last Updated:** March 2026
**Version:** 1.0