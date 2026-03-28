# Juice Shop Vulnerabilities

A collection of ethical security research exercises on OWASP Juice Shop.  
Includes detailed documentation, screenshots, and analysis of web application vulnerabilities.

> ⚠️ Disclaimer  
> All findings are based on OWASP Juice Shop, a deliberately vulnerable web application for security learning purposes.  
> No unauthorized testing on live systems was conducted.

## Table of Contents
1. [IDOR – Access Another User's Basket](#idor---access-another-users-basket)

## IDOR – Access Another User's Basket
- Type: Broken Access Control / Insecure Direct Object Reference (IDOR)
- Auth required: Yes
- Description: Demonstrates how modifying a `basketId` allows access to another user's shopping basket.
- [View Details & PoC](./IDOR-access-other-users-basket/PoC.md)