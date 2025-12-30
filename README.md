# Selenium Login Test Automation

A Python-based test automation project using Selenium WebDriver to validate login functionality on the OrangeHRM demo application.

## 🚀 Features

- Automated login testing with valid and invalid credentials
- Page Object Model (POM) design pattern implementation
- Cross-browser testing support (Chrome)
- HTML test execution reports
- Comprehensive error validation

## 🛠 Technologies Used

- **Python** - Programming language
- **Selenium WebDriver** - Browser automation framework
- **webdriver-manager** - Automatic WebDriver management
- **HtmlTestRunner** - HTML test report generation
- **unittest** - Python's built-in testing framework

## 📋 Prerequisites

- Python 3.7 or higher
- Chrome browser installed
- Internet connection (for WebDriver download)

## 🔧 Installation

1. **Clone the repository:**
   ```bash
   git clone <repository_URL>
   cd login-test-automation-main
   ```

2. **Install dependencies:**
   ```bash
   pip install selenium webdriver-manager HtmlTestRunner
   ```

## 🏃‍♂️ Usage

### Running Tests

Execute the test suite from the project root:

```bash
python Tests/login.py
```

### Test Execution Reports

HTML reports are automatically generated in the `Reports/` directory after test completion. Open the generated HTML file in a browser to view detailed test results.

## 🧪 Test Cases

### test_login_not_valid
- **Purpose:** Validate error handling for invalid credentials
- **Steps:**
  - Enter valid username with incorrect password
  - Click login button
- **Expected Result:** "Invalid credentials" error message displayed

### test_login_valid
- **Purpose:** Verify successful login flow
- **Steps:**
  - Enter valid username and password
  - Click login button
  - Verify dashboard redirection
  - Perform logout
- **Expected Result:** Successful login and redirection to dashboard

## 📁 Project Structure

```
login-test-automation-main/
├── README.md                 # Project documentation
├── main.py                   # Default PyCharm template (unused)
├── Locators/
│   └── locators.py          # Web element locators (XPath)
├── Pages/
│   ├── loginPage.py         # Login page object model
│   └── homePage.py          # Home/dashboard page object model
├── Tests/
│   └── login.py             # Test cases implementation
└── Reports/                 # Generated HTML test reports (created after execution)
```

## 🎯 Test Configuration

- **Test URL:** https://opensource-demo.orangehrmlive.com/web/index.php/auth/login
- **Valid Credentials:**
  - Username: `Admin`
  - Password: `admin123`
- **Browser:** Chrome (headless capable)
- **Timeouts:** Implicit wait (10s), Explicit waits (up to 100s for error messages)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 Acknowledgments

- [OrangeHRM](https://www.orangehrm.com/) for providing the demo application
- [Selenium](https://www.selenium.dev/) community for the robust testing framework
- [webdriver-manager](https://github.com/SergeyPirogov/webdriver-manager) for simplified WebDriver management

## 📄 License

This project is for educational purposes. Please refer to the OrangeHRM demo terms of use.

