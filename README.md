# Manual Testing on – EasyPay (MFS Mobile App)

<div style="font-size: 16px; line-height: 1.8;">

## Overview

This project involves in-depth manual testing of a transaction app's essential financial features. The focus areas include validating merchant payments, utility bill transactions, service charge calculations, cashback rewards, loan processing, and repayment workflows. The scope encompasses defining rule-based acceptance criteria, developing comprehensive test cases, detecting bugs, and prioritizing fixes to ensure transaction accuracy and an excellent user experience.
## Project Scenario
#### Feature 1:
In an MFS mobile app named **EasyPay**, customers can pay any merchant and utility bills.

<span style="margin-left: 20px; display: inline-block;">• For each **merchant bill payment**, a **1% service charge** will be deducted from the customer's balance, with a **minimum transaction fee of 5 TK**.</span>  
<span style="margin-left: 20px; display: inline-block;">• If a customer makes a transaction of **more than 5000 TK**, they will get a **10% cashback**.</span>  
<span style="margin-left: 20px; display: inline-block;">• If the customer makes a transaction of **more than 10,000 TK**, they will receive a **maximum of 20% cashback, capped at 3000 TK**.</span>  
<span style="margin-left: 20px; display: inline-block;">• **No cashback** will be applied for **utility bills**.</span>

#### Feature 2:
If a customer has a **balance of less than 100 TK**, they can apply for a **loan of up to 20,000 TK**.

<span style="margin-left: 20px; display: inline-block;">• If the customer repays the loan **within 30 days** from the loan initiation day, **no interest** will be charged.</span>  
<span style="margin-left: 20px; display: inline-block;">• If the customer fails to repay within this period, a **daily interest of 1.8% (compound)** will be applied on the remaining amount.</span>  
<span style="margin-left: 20px; display: inline-block;">• If a customer has already paid **50% of the remaining payment**, they are **eligible to apply for another loan**.</span>

<br>

### 1. Acceptance Criteria (Rule-Based Standards) <span style="color: gray;"></span>
Write the acceptance criteria for both Feature 1 and Feature 2 based on rule-based standards.

### 2. Test Cases (Positive & Negative) <span style="color: gray;"></span>
Write test cases (Positive & Negative) for Feature 1 and Feature 2 in a standard test case format.

### 3. Bug/Improvement Report <span style="color: gray;"></span>

Perform exploratory testing on the following site and list bugs/improvements with appropriate priority and severity. Marks: 10

URL: https://dmoneyportal.roadtocareer.net/

Username: admin@dmoney.com

Password: 1234

Suggested Activities:

**General Activities You Can Perform:**  
<span style="margin-left: 20px;">i. Login as admin </span>  
<span style="margin-left: 20px;">ii. Create Customer, Agent, Merchant</span>  
<span style="margin-left: 20px;">iii. Give initial amount to your newly created Agent from SYSTEM account (user: system@roadtocareer.net; pass: 1234)</span>  
<span style="margin-left: 20px;">iv. Login by each user</span>  
<span style="margin-left: 20px;">v. Do various transactions for each user role</span>  
<span style="margin-left: 20px;">vi. Check balance and statement</span>




### 4. Checklist based on the test cases <span style="color: gray;"></span>


<br>**All detailed documentation (Acceptance Criteria, Test Cases, Bug Reports, Priority Table, and Checklist) can be found [here](https://drive.google.com/drive/folders/10KOUufGTjpaKKGWt3fO2Ia8Xzzd2iovq?usp=sharing)**  

</div>
