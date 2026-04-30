# Triage Agent Design & Evaluation

## 1. Approach

I built a single AI agent to handle all customer messages.

The agent uses a large language model (Claude on AWS Bedrock).  
It reads the message and decides:

- category  
- priority  
- route  
- human review  
- reply  

All decisions are done in one step.  
This makes the system simple and consistent.

---

## 2. Prompt Design

The prompt is split into clear parts:

- classification rules  
- priority rules  
- routing rules  
- human review rules  
- tone rules  

I also added a fixed thinking order:

1. category  
2. priority  
3. route  
4. human review  
5. reply  
6. reasoning  

This helps the model stay consistent.

I also added:

- good and bad reply examples  
- strict JSON output rule  

---

## 3. Human Review Strategy

This part was the most important.

### First attempt

At first, I marked many cases as human review when:

- the case looked complex  
- the request had many parts  

This caused too many flags.

---

### Final approach

I changed the rule to:

> Only flag when the AI is not confident.

Now:

- complaints → true  
- non-English → true  
- unclear message → true  

But:

- normal booking → false  
- normal quote → false  
- clear emergency → false  

This improved the accuracy a lot.

---

## 4. Results

Final results:
Strict Accuracy: 0.85
category: 1.0
priority: 1.0
route_to: 0.95
needs_human_review: 0.9


The system works well in most cases.

---

## 5. Error Analysis

Most errors are small.

### 1. Human review

Some cases are hard to judge.  
The benchmark is not always consistent.

---

### 2. Routing

One case had a small routing difference.  
This can be improved with clearer rules.

---

## 6. Strengths

- simple design  
- clear rules  
- stable output  
- natural replies  
- easy to improve  

---

## 7. Limitations

- depends on prompt quality  
- some decisions are subjective  
- no memory or history  

---

## 8. Future Improvements

If I had more time, I would:

- add more examples  
- improve edge case rules  
- add validation for output  

---

## 9. Summary

The system is simple and works well.

It shows:

- clear thinking  
- good use of AI  
- ability to improve step by step  
