# README.md — Sales


## Data vs Invention

**Test A — Generic prompt:**
Hi [First Name],

Managing healthcare operations efficiently while maintaining quality patient care can be challenging. Our software solutions are designed to streamline workflows, reduce administrative tasks, and improve operational efficiency.

I'd love to explore how we could support your organization's needs. Would you be available for a quick 15-minute call next week?

Best regards,  
[Your Name]  
[Company Name]


**Test B — Data-driven prompt:**

Hi Sophie,

I understand that MediCare Solutions currently relies on Excel and paper-based patient records, resulting in a heavy manual workload and a lack of centralized patient data.

With your upcoming Q3 audit, I'd love to discuss how a software solution could help centralize your patient records and simplify your operations.

Would you be available for a brief introductory call?

Best regards,  
[Your Name]



## Reading the Room

**Step 2 result — Without system prompt:**
Dear Sophie Nguyen,  
I understand that MediCare Solutions currently relies on Excel and paper-based patient records.  
Managing patient data without a centralized system can create a heavy manual workload.  
With your Q3 audit approaching, would you be open to discussing a potential solution?  
Best regards,


**Step 2 result — With system prompt:**
Dear Sophie Nguyen,

I understand MediCare Solutions currently relies on Excel and paper-based patient records.
I'd like to discuss how centralizing patient data could help reduce your heavy manual workload.
Would you be open to discussing a solution before your Q3 audit?
Best regards,


## First Email

**System prompt used in outreach.py:**

You are a sales representative at a software company.
Write short, professional, and personalized outreach emails.

Address the contact by name if provided.
Use only the information from the client profile.
Never invent facts or guess missing information.
Reference at least 2 specific details when available.
Write between 5 and 8 lines.
End with a clear call to action.

**User prompt template used in outreach.py:**

Here is the client profile:

{client_profile}

Write a personalized outreach email for this client.
Reference at least 2 specific details when available.
Follow the rules defined in your system prompt.


## Three Clients No Excuses

**Which client was hardest to write for and why:**

Client 3 was the hardest to write for because all important
information was missing, making personalization difficult
without inventing facts.

**System prompt addition used to handle outdated data:**

Client information may be outdated.
Naturally ask whether the provided information is still relevant.
Acknowledge uncertainty without apologies or disclaimers.
Maintain a professional and personal tone.


