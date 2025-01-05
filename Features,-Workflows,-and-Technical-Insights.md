# AI-Powered Meal Planner

Welcome to the AI-Powered Meal Planner documentation! Our application harnesses the power of artificial intelligence to transform how people approach their nutrition and health goals. This app encourages users to take better care of their diet and overall well-being.

## Core Features

<img width="818" alt="image" src="https://github.com/user-attachments/assets/a3e32b32-1fd0-4c7f-8a7f-2fcfc951d0b9" />

### 🏥 Smart Medical Report Analysis

Transform complex medical data into actionable insights.

*  **Upload & Analyze:** Securely upload medical reports through our intuitive interface

*  **Instant Insights:** Receive comprehensive analysis of your health markers

*  **Interactive Discussion:** Engage with our specialized medical chatbot for deeper understanding

### 🥗 Personalized Diet Planning

Every body is unique, and so should be every diet plan. Our AI engine creates tailored meal plans that adapt to your specific health needs:

* **Health-First Approach:** Custom plans for various conditions including diabetes, hypertension, and weight management

*  **Exercise Integration:** Complementary workout recommendations that sync with your dietary goals

*  **Meal Analysis:**  Analysis of meal base on user details tells user either this healthy or not.

*  **Chatbot Interaction:**  For discussing the food analysis and diet plan related queries.

### 🍽️ Real-Time Meal Analysis

Make confident food choices with our innovative meal analysis feature.

* **Visual Analysis:** Simply snap a photo of your meal

* **Instant Feedback:** Get immediate insights on nutritional value and suitability

* **Health Compatibility:** Understand how each meal aligns with your health conditions

* **Exercise Integration:** Complementary workout recommendations that sync with your dietary goals

* **Chatbot Assistance**  Helps to make their health better

## App Usage Flow
### Feature Walkthrough
**Personalized Diet Plan Generation** 
* **Fill out the provided form** with your health details to receive a personalized diet plan tailored to your specific needs.
* **Receive exercise video recommendations** aligned with your diet plan to support a healthier lifestyle.
* **Upload an image** of your meal to analyze whether it aligns with your health condition. The app provides insights into whether the food is healthy for you.
* **Use the chatbot** for personalized discussions about your diet plan or meal images. This interactive feature ensures users can get detailed, tailored guidance.

**Medical Report Analysis**
* Users can upload an image of their medical report directly in the app.
* The app provides a dedicated chatbot designed to analyze and discuss the report with the user.
* **Through the chatbot**, users receive personalized guidance related to their medical report, ensuring clarity and actionable insights.

**Meal Analyzer**
* Users can upload an image of their meal along with filling out a form to provide details about their health condition.
* The app analyzes the meal based on the provided health information and offers insights on whether the meal is suitable for the user’s health.
* **Exercise Recommendations:** Personalized exercise videos are suggested to complement the meal analysis and support the user’s health goals.
* **Interactive Chatbot:** A chatbot is available for further discussion about the meal analysis or recommended diet plans, offering a personalized and interactive experience.

***

## Technical Architecture

### Technology Stack

**Frontend**

* **Framework:** Bootstrap
* **Styling:** Modern CSS with Bootstrap enhancements
* **Interactivity:** JavaScript with AJAX for seamless API interactions
* **Responsiveness:** Mobile-first design principles

**Backend**

* **Framework:** Flask 
* **Programming Language:** Python
* **AI Engine:** Google Gemini Model (gemini-1.5-flash) [Google AI Studio](https://aistudio.google.com/prompts/new_chat)

## Data Flow Architecture

### Diet Plan Generation 

User submits health details → Backend calls LLM → Personalized diet plan generated → Sent to frontend.

### Meal Analysis 

User add details and uploads meal image → LLM analyzes → Result sent back → Exercise videos recommended → Chatbot available for further discussion.

### Report Analysis 

User uploads medical report → LLM extracts insights → Chatbot opens for detailed discussions.

## Mobile Experience

Our responsive design ensures a seamless experience across all devices:

* **Adaptive UI:** Optimized interfaces for both desktop and mobile

