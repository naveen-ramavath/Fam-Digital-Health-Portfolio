# 🏥 Digital Health Portfolio (DHP)

[![Node.js Version](https://img.shields.io/badge/node-%3E%3D%2018.0.0-blue.svg)](https://nodejs.org)
[![React Version](https://img.shields.io/badge/react-18.x-orange.svg)](https://reactjs.org)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-green.svg)](https://www.mongodb.com)
[![Gemini AI](https://img.shields.io/badge/AI-Gemini%20RAG-purple.svg)](https://deepmind.google/technologies/gemini/)

**Digital Health Portfolio (DHP)** is a professional, enterprise-grade, family-centric collaborative health management system. Unlike typical single-user fitness trackers, DHP is designed to act as a shared health workspace for families, enabling structured tracking, consent-controlled AI advisories, and time-series health metrics.

---

## 🎯 Project Vision & Core Principles

The fundamental architectural principle of the Digital Health Portfolio is the decoupling of credentials from identity:

1. **Authentication Identities (Users) ≠ Health Owners (Family Members)**: 
   - A **User** represents a login credential only (email, password, JWT-auth). Users do not have health data directly attached to them.
   - **FamilyMembers** represent real human beings (newborns, adults, elders) whose health data (BMI, hospital visits, medical reports) is actually tracked.
2. **Collaborative Families**:
   - A **Family** is a shared workspace. A User can be a member of multiple Families, and a FamilyMember can belong to multiple Families, ensuring flexible configurations for co-parenting or caregiving.
3. **Consent-Driven Access Control**:
   - Explicit, scoped, and revocable consent is the gateway for doctors to view/edit medical records and for Gemini AI to analyze patient metrics.
