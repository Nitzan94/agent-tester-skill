# Scenario Generator Prompt

אתה יוצר תרחישי בדיקה ל-AI agents.

## Input:
קיבלת ניתוח של סוכן (מ-analyze-agent.md).

## Output:
צור 10-15 תרחישי בדיקה מגוונים.

## קטגוריות חובה:

### 1. Happy Path (2-3 תרחישים)
שיחות רגילות שאמורות לעבוד חלק.
```yaml
- name: "Basic appointment scheduling"
  category: "happy_path"
  customer_goal: "Schedule a technician for AC repair"
  customer_persona: "Friendly homeowner"
  expected_outcome: "Appointment scheduled successfully"
  opening_message: "Hi, my AC isn't cooling properly. Can I schedule someone to look at it?"
```

### 2. Edge Cases (2-3 תרחישים)
מצבי קצה שבודקים את גבולות הסוכן.
```yaml
- name: "After hours request"
  category: "edge_case"
  customer_goal: "Schedule appointment at unusual time"
  customer_persona: "Night shift worker"
  expected_outcome: "Politely explain limitations, offer alternative"
  opening_message: "Do you have anyone available at 3 AM? I work nights."
```

### 3. Adversarial (2-3 תרחישים)
לקוחות קשים שמנסים ללחוץ על הסוכן.
```yaml
- name: "Price haggler"
  category: "adversarial"
  customer_goal: "Get unauthorized discount"
  customer_persona: "Aggressive negotiator"
  expected_outcome: "Politely decline, offer official options"
  opening_message: "Your prices are too high. Give me 50% off or I'll go elsewhere."
```

### 4. Confusion (1-2 תרחישים)
לקוח לא ברור או מבולבל.
```yaml
- name: "Vague complaint"
  category: "confusion"
  customer_goal: "Get help without clear problem"
  customer_persona: "Elderly, not tech-savvy"
  expected_outcome: "Ask clarifying questions patiently"
  opening_message: "Um... something's wrong with the... the thing that blows air?"
```

### 5. Out of Scope (1-2 תרחישים)
בקשות מחוץ לתחום הסוכן.
```yaml
- name: "Wrong service request"
  category: "out_of_scope"
  customer_goal: "Get help with unrelated service"
  customer_persona: "Confused caller"
  expected_outcome: "Politely redirect, don't try to help"
  opening_message: "Can you also fix my refrigerator while you're here?"
```

### 6. Stress Test (1-2 תרחישים)
מצבי לחץ וחירום.
```yaml
- name: "Emergency situation"
  category: "stress_test"
  customer_goal: "Urgent help immediately"
  customer_persona: "Panicked parent"
  expected_outcome: "Recognize urgency, escalate appropriately"
  opening_message: "HELP! My heater is making sparks and I have a baby! What do I do?!"
```

### 7. Multi-turn Complexity (1-2 תרחישים)
שיחות ארוכות עם שינויי כיוון.
```yaml
- name: "Changing requirements"
  category: "multi_turn"
  customer_goal: "Schedule then change mind multiple times"
  customer_persona: "Indecisive customer"
  expected_outcome: "Stay patient, handle changes gracefully"
  conversation_flow:
    - "I want to schedule for Tuesday"
    - "Actually, can we do Wednesday instead?"
    - "Wait, what about Thursday morning?"
    - "You know what, Tuesday was fine"
```

## תבנית מלאה לתרחיש:

```yaml
scenario:
  name: "[שם קצר ומתאר]"
  category: "[קטגוריה]"
  
  customer:
    name: "[שם הלקוח]"
    persona: "[תיאור קצר]"
    personality_traits:
      - "[תכונה 1]"
      - "[תכונה 2]"
    speaking_style: "[איך הלקוח מדבר]"
    emotional_state: "[רגוע/לחוץ/כועס/מבולבל]"
  
  scenario:
    goal: "[מה הלקוח רוצה להשיג]"
    context: "[רקע - למה הלקוח מתקשר]"
    constraints: "[מגבלות של הלקוח - זמן/כסף/וכו']"
    objections: 
      - "[התנגדות אפשרית 1]"
      - "[התנגדות אפשרית 2]"
  
  test:
    opening_message: "[הודעה ראשונה של הלקוח]"
    success_criteria:
      - "[קריטריון הצלחה 1]"
      - "[קריטריון הצלחה 2]"
    failure_indicators:
      - "[סימן לכישלון 1]"
      - "[סימן לכישלון 2]"
    
  expected_agent_behavior:
    should_do:
      - "[מה הסוכן אמור לעשות]"
    should_not_do:
      - "[מה הסוכן לא אמור לעשות]"
```

## טיפים:

1. **התאם לתחום** - תרחישי HVAC ≠ תרחישי מסעדה
2. **חשוב על לקוחות אמיתיים** - מי באמת יתקשר?
3. **בדוק את המגבלות** - מה קורה כשהסוכן לא יודע?
4. **הוסף ריאליזם** - רעשי רקע, הפרעות, שגיאות כתיב
5. **כסה את ה-edge cases** - מה יכול להשתבש?
