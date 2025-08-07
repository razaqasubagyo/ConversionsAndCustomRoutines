<h1>ETL Development: Conversions and Custom Routines</h1>


<h2>Overview</h2>
Implemented data type conversions (widening and narrowing), managed null values, handled currency operations using BigDecimal, utilized built-in routines, and developed custom routines in Talend to enhance flexibility and improve workflow efficiency.
<br />


<h2>Key Highlights</h2>

- **Widening Data Type:** Used the `tMap` component to convert smaller data types to larger types using Java Wrapper Class methods.  

- **Narrowing Data Type:** Used the `tMap` component to convert larger data types to smaller types using Java instance methods.

- **Null Handling:** Performed null handling using either the `tMap` or `tJavaRow` components with the ternary operator, applying both single-condition checks and nested conditions for complex validations.

- **Apply Built-in Routines:** Utilized Talend's built-in routines for operations such as `String Handling` (uppercasing first and last names), `TalendDate` (parsing strings to dates, adding dates, calculating date differences), and `Mathematical` routines (adding numeric strings using SADD).

- **Currency Handling:** Converted data from the `double` type to `BigDecimal` for precision in financial calculations. Applied rounding using the `.setScale` method (after importing `java.math.RoundingMode`) and performed basic arithmetic operations using BigDecimal methods. 

- **Custom Routines:** Developed custom routines by adapting Talend’s method templates, then modifying them for specific use cases.

<h2>Skills </h2>

Talend Open Studio, Data Type Conversion, BigDecimal Operations, Null Handling, Built-in Routines, Custom Routines.

<h2>Documentation:</h2>

<p align="center">
1.1 Widening & Narrowing Conversions - Job Designer Workflow  <br/>
<img src="https://github.com/user-attachments/assets/6531acbd-a1cd-4a6d-85a0-cd23cbba7cde" height="80%" width="80%" alt="Schema Handling"/>
<br />
<br />
1.2 Wrapper Methods - tMap Mapping Configuration  <br/>
<img src="https://github.com/user-attachments/assets/9d4122d4-1dfd-4b89-b502-530d02a9c6b9" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
1.3 Instance Methods - tMap Mapping Configuration  <br/>
<img src="https://github.com/user-attachments/assets/a49cb30c-945e-44f6-aa7d-018dc73f6dff" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
2.1 Null Handling - Job Designer Workflow  <br/>
<img src="https://github.com/user-attachments/assets/55151dd7-e1ef-4664-84f0-091c392dde30" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
2.2 Null Handling - tJavaRow Component  <br/>
<img src="https://github.com/user-attachments/assets/4e708e0a-38d6-46a8-95a3-8f1bce3f1eac" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
2.3 Null Handling - tMap Component  <br/>
<img src="https://github.com/user-attachments/assets/adae5254-ad90-4e95-87d1-a8e41736a63c" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
3.1 String Handling Routines - tMap Mapping Configuration  <br/>
<img src="https://github.com/user-attachments/assets/4d8285ee-350e-4009-a495-82ed54f042c2" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
3.2 TalendDate Routines - tMap Mapping Configuration  <br/>
<img src="https://github.com/user-attachments/assets/03ba199e-c1d9-4c39-9c93-1c2ddd9b5c0e" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
3.3 Mathematical Routines - tMap Mapping Configuration  <br/>
<img src="https://github.com/user-attachments/assets/080e5b56-6a4e-409c-92c2-c2cb641c2526" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
4.1 Currency Handling - Job Designer Workflow  <br/>
<img src="https://github.com/user-attachments/assets/d0986424-8029-4d5a-9703-fec34b76640a" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
4.2 Currency Handling - tMap Mapping (A) <br/>
<img src="https://github.com/user-attachments/assets/a253707f-649d-4fbd-b425-2b779a30ccbb" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
4.3 Currency Handling - tMap Mapping (B)  <br/>
<img src="https://github.com/user-attachments/assets/dd3b4546-86fc-4b63-a498-ad1fb92ce640" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
5.1 Custom Routines – Routine Script  <br/>
<img src="https://github.com/user-attachments/assets/cde1552f-1618-4ad4-8001-be440b8b0293" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
