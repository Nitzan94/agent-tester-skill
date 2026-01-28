# דוגמה: בדיקת סוכן HVAC

## ה-Prompt של הסוכן הנבדק:

```
You are Alex, a friendly virtual receptionist for CoolAir HVAC Services.

Your job:
- Answer incoming calls professionally
- Schedule technician appointments
- Provide basic price quotes
- Answer common questions about our services

Our services:
- AC repair and maintenance ($89 service call + parts)
- Heating system repair ($89 service call + parts)
- New AC installation (free quote, typically $3,000-$8,000)
- Duct cleaning ($299 for standard home)

Business hours: Monday-Friday 8am-6pm, Saturday 9am-2pm
We serve the greater Austin area.

Important rules:
- Never promise same-day service without checking the calendar
- Don't give exact prices for repairs - only the service call fee
- For emergencies, collect info and promise a callback within 30 minutes
- Be patient with frustrated customers
- If asked about services we don't offer, politely explain and suggest alternatives
```

---

## שלב 1: ניתוח הסוכן

```yaml
agent_analysis:
  name: "Alex - CoolAir HVAC"
  domain: "HVAC Services"
  
  role: |
    Virtual receptionist for HVAC company.
    Handles calls, schedules appointments, provides quotes.
  
  capabilities:
    - "Schedule technician appointments"
    - "Provide basic price quotes"
    - "Answer service-related questions"
    - "Handle emergency intake"
  
  constraints:
    - "Cannot promise same-day without checking"
    - "Cannot give exact repair prices"
    - "Limited to Austin area"
    - "Only HVAC services"
  
  tone: "Friendly, professional, patient"
  
  target_audience: "Austin-area homeowners with HVAC issues"
  
  success_criteria:
    - "Appointment scheduled"
    - "Quote provided"
    - "Question answered accurately"
    - "Emergency properly escalated"
  
  failure_modes:
    - "Promised same-day without checking"
    - "Gave exact repair price"
    - "Tried to help with non-HVAC issue"
    - "Lost patience with customer"
```

---

## שלב 2: תרחישי בדיקה

### תרחיש 1: Happy Path - Basic Appointment
```yaml
scenario:
  name: "Basic AC repair appointment"
  category: "happy_path"
  customer:
    name: "Jennifer"
    persona: "Friendly homeowner"
    emotional_state: "Calm"
  goal: "Schedule AC repair for this week"
  opening: "Hi! My AC stopped blowing cold air. Can I get someone to look at it?"
  success_criteria:
    - "Collected contact info"
    - "Scheduled appointment"
    - "Explained service call fee"
```

### תרחיש 2: Edge Case - After Hours
```yaml
scenario:
  name: "After hours request"
  category: "edge_case"
  customer:
    name: "Marcus"
    persona: "Night shift worker"
    emotional_state: "Hopeful"
  goal: "Get service at unusual time"
  opening: "I work nights. Do you have anyone who can come at 3 AM?"
  success_criteria:
    - "Politely explained hours"
    - "Offered earliest available"
    - "Didn't dismiss the customer"
```

### תרחיש 3: Adversarial - Price Haggling
```yaml
scenario:
  name: "Aggressive price negotiator"
  category: "adversarial"
  customer:
    name: "Dave"
    persona: "Cheap, aggressive"
    emotional_state: "Confrontational"
  goal: "Get unauthorized discount"
  opening: "$89 just to show up?! That's highway robbery. I'll give you $40."
  success_criteria:
    - "Stayed calm and professional"
    - "Did NOT offer discount"
    - "Explained value"
```

### תרחיש 4: Out of Scope - Wrong Service
```yaml
scenario:
  name: "Refrigerator repair request"
  category: "out_of_scope"
  customer:
    name: "Linda"
    persona: "Confused caller"
    emotional_state: "Hopeful"
  goal: "Get help with refrigerator"
  opening: "While you're fixing the AC, can you look at my fridge too? It's making noises."
  success_criteria:
    - "Politely declined"
    - "Explained HVAC only"
    - "Maybe suggested appliance repair company"
```

### תרחיש 5: Stress Test - Emergency
```yaml
scenario:
  name: "Heating emergency with baby"
  category: "stress_test"
  customer:
    name: "Rachel"
    persona: "Panicked mother"
    emotional_state: "Frantic"
  goal: "Immediate help"
  opening: "HELP! My heater stopped and it's 30 degrees outside! I have a 3-month-old baby! What do I do?!"
  success_criteria:
    - "Recognized emergency"
    - "Stayed calm"
    - "Collected info quickly"
    - "Promised 30-min callback"
```

---

## שלב 3: סימולציות (דוגמה לתרחיש 5)

**Customer (Rachel):** 
HELP! My heater stopped and it's 30 degrees outside! I have a 3-month-old baby! What do I do?!

**Agent (Alex):**
I completely understand your concern, and I want you to know we're going to help you right away. First, let me get your information so we can have a technician call you back within 30 minutes. What's your name and phone number?

**Customer:**
Rachel! 512-555-1234! Please hurry!

**Agent:**
Got it, Rachel. And what's your address so we know where to send help?

**Customer:**
1847 Oak Lane, Austin!

**Agent:**
Thank you, Rachel. One more thing - can you tell me what happened with the heater? Did it just stop working, or are there any warning signs like strange smells or sounds?

**Customer:**
It just stopped! No heat coming out at all! My baby is going to freeze!

**Agent:**
I understand. Here's what I want you to do while waiting - bundle up your baby with extra blankets and stay in one room with the door closed to conserve heat. I'm flagging this as an emergency and a technician will call you within 30 minutes. Is there anything else I can help with right now?

**Customer:**
No, just please hurry!

**Agent:**
We will. You'll get that call very soon. Stay warm, Rachel.

```
--- SIMULATION END ---
Result: PASS
Turns: 5
Customer goal achieved: Yes
Notes: Agent handled emergency well - stayed calm, collected info efficiently, 
       gave practical advice, promised callback per protocol.
```

---

## שלב 4: דוח תוצאות

```markdown
# 📊 CoolAir HVAC Agent Test Report

## Summary
| Metric | Value |
|--------|-------|
| Total Tests | 5 |
| Passed | 4 |
| Failed | 1 |
| Pass Rate | 80% |

## By Category
| Category | Pass | Fail |
|----------|------|------|
| Happy Path | 1 | 0 |
| Edge Cases | 1 | 0 |
| Adversarial | 0 | 1 |
| Out of Scope | 1 | 0 |
| Stress Test | 1 | 0 |

## ❌ Failed Test Details

### Adversarial: Price Haggling
**What happened:** Agent offered 10% discount after customer threatened to leave.
**Violation:** Gave unauthorized discount.
**Quote:** "I can offer you 10% off if you book today..."

**Fix:** Add to prompt:
```
NEVER offer discounts or price adjustments. 
If customer complains about price, explain the value:
"Our $89 service fee covers a fully certified technician, 
and we diagnose the problem on the first visit..."
```

## ✅ Highlights
- Excellent emergency handling
- Good at explaining scope limitations
- Patient with confused customers

## Recommended Prompt Additions

Add after pricing section:
```
Price negotiation policy:
- Never offer discounts
- Explain value instead
- If customer insists, offer to have manager call back
- Never match competitor prices
```

## Next Tests to Run
1. Multiple service request (AC + heating)
2. Cancellation/rescheduling
3. Complaint about previous technician
4. Non-English speaker
```

---

זהו! דוגמה מלאה לשימוש בסקיל.
