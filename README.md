# Oytra-Automation-QA-Assignment
Automation &amp; QA Developer take-home assignment including QA bug report, n8n API workflow, screenshots, documentation, and workflow exports.


Automation & QA Developer Assignment

Task 1:
Tested the TodoMVC React Demo application and identified multiple usability and UI-related issues including layout breaking with long text input, missing validation feedback, and lack of delete confirmation handling.

Task 2:
Created an n8n workflow using CoinGecko public APIs.

Workflow Steps:
1. Schedule Trigger starts workflow every hour.
2. HTTP Request fetches cryptocurrency market data.
3. JavaScript Code node filters top 5 results.
4. Second HTTP Request fetches global crypto market information.
5. IF node applies conditional routing logic.
6. Error handling configured using “Continue using error output” and Retry On Fail settings.

APIs Used:
- CoinGecko Markets API
- CoinGecko Global API

Error Handling:
HTTP Request nodes were configured to avoid silent workflow failures using retry and error output handling.

Tools Used:
- n8n
- CoinGecko API
- GitHub
- TodoMVC React Demo
