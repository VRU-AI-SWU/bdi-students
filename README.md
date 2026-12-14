# Advanced AI-Driven Data Science & Decision Intelligence · Notebooks

[English](README.en.md)

Notebook สำหรับหลักสูตรอบรม **การพัฒนาทักษะด้านวิทยาศาสตร์ข้อมูลขั้นสูงด้วยปัญญาประดิษฐ์ เพื่อการวิเคราะห์เชิงคาดการณ์และการตัดสินใจอัจฉริยะ**
หลักสูตรอบรมเชิงปฏิบัติการ 18 ชั่วโมง (3 วัน) สนับสนุนโดยสถาบันข้อมูลขนาดใหญ่ (องค์การมหาชน)
จัดทำโดยคณาจารย์ภาควิชาวิทยาการคอมพิวเตอร์ คณะวิทยาศาสตร์ มหาวิทยาลัยศรีนครินทรวิโรฒ

📖 **เว็บไซต์หลักสูตร** (เนื้อหาแต่ละ module และเฉลยพร้อม output ทีละ cell): https://vru-ai-swu.github.io/bdi-students/

## เริ่มต้นใช้งาน

**สิ่งที่ต้องมี:** บัญชี Google (บัญชีฟรีใช้ได้) และเบราว์เซอร์ ไม่ต้องติดตั้งอะไรในเครื่อง

1. **เปิด lab:** กดปุ่ม ![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg) ในตารางด้านล่าง notebook จะเปิดใน Google Colab
2. **บันทึกสำเนาของตัวเอง:** เมนู **File → Save a copy in Drive** ก่อนเริ่มเขียน ถ้าไม่บันทึก งานที่ทำจะหายเมื่อปิดหน้า
3. **รันจากบนลงล่าง:** กด `Shift + Enter` ทีละ cell (cell แรกติดตั้ง package รุ่นที่หลักสูตรใช้) หรือ **Runtime → Run all**
4. **ทำส่วนที่ต้องลงมือทำ** แล้วรัน cell 🔎 เพื่อตรวจคำตอบ

## สัญลักษณ์ใน notebook

| สัญลักษณ์ | ความหมาย |
|---|---|
| ✏️ **TODO** | เติมโค้ดแทนที่ `___` หรือ `...` |
| 🤖 **Gemini** | งานที่ให้ Gemini ช่วยเขียนโค้ดหรือรายงาน มี prompt ให้ และมีรายการ "จุดที่ Gemini มักพลาด" ให้ระวัง |
| 🔎 **ตรวจ** | cell ตรวจผลของคุณหรือของ Gemini ถ้าไม่ผ่านจะบอกว่าผิดตรงไหน |
| 🤔 **ลองคิดก่อน** | คำถามให้คิดและเขียนคำตอบสั้นๆ ก่อนดูเฉลย |

## ลงมือทำก่อน แล้วค่อยดูเฉลย

ทุก lab มี 2 ฉบับ: **✏️ ลงมือทำ** (starter) และ **✅ เฉลย** ให้เปิดฉบับลงมือทำก่อนเสมอ ถ้าติดจริงๆ
ค่อยเปิดหน้า lab บนเว็บไซต์หลักสูตร ซึ่งซ่อนเฉลยไว้ทีละจุดให้กดเปิดเฉพาะที่ต้องการ

## ใช้ Gemini ใน Colab

- **แผง Gemini:** กดปุ่ม ✦ ด้านล่างของ Colab แล้วพิมพ์ prompt ตามที่ lab ให้ Gemini จะเขียนโค้ดลง cell ให้กด **Accept and run** หรือแก้ก่อนรัน
- **Gemini ในโค้ด** (`from google.colab import ai`): ใช้บัญชี Google ที่ล็อกอินอยู่ ไม่ต้องมี API key
- **คำตอบของ Gemini เปลี่ยนไปทุกครั้ง** ของคุณอาจต่างจากเฉลย สิ่งที่ต้องผ่านคือ cell 🔎 ไม่ใช่ข้อความให้ตรงกัน
- **อย่าเชื่อ Gemini ทันที:** ตรวจตัวเลขและข้อสรุปทุกครั้ง นี่คือทักษะหลักของหลักสูตร
- **ห้ามใส่ข้อมูลจริงของหน่วยงานหรือข้อมูลส่วนบุคคล** ลงใน Gemini ใช้เฉพาะข้อมูลของหลักสูตร

## Labs

### Module 1: วิทยาศาสตร์ข้อมูลขั้นสูงร่วมกับ Generative AI

| Lab | ✏️ ลงมือทำ | ✅ เฉลย |
|---|---|---|
| Lab 1: ตั้งโจทย์ให้ถูก แล้วให้ Gemini ช่วยสำรวจข้อมูล | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab1-framing-eda.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab1-framing-eda.ipynb) |
| Lab 2: เจอ "กลุ่มผิดปกติ" 4 กลุ่ม จริงกี่กลุ่ม | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab2-validation.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab2-validation.ipynb) |
| Lab 3: โมเดลพยากรณ์ PM2.5 ที่ดีเกินจริง (Data Leakage) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab3-features-leakage.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab3-features-leakage.ipynb) |
| Lab 4: ตรวจรายงานที่ Gemini เขียน (Exercise) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab4-verify-ai.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m1-genai-data-science/m1-lab4-verify-ai.ipynb) |

### Module 2: การสร้างแบบจำลองพยากรณ์ขั้นสูง

| Lab | ✏️ ลงมือทำ | ✅ เฉลย |
|---|---|---|
| Lab 1: Ensemble กับ baseline และการจูนที่ไม่แตะ test | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab1-ensembles-tuning.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab1-ensembles-tuning.ipynb) |
| Lab 2: Accuracy 79% ที่ไม่มีความหมาย (Imbalanced data) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab2-evaluation-imbalance.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab2-evaluation-imbalance.ipynb) |
| Lab 3: ความน่าจะเป็นที่เชื่อได้ และ threshold จากต้นทุน (Exercise) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab3-calibration-cost.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab3-calibration-cost.ipynb) |
| Lab 4: อธิบายโมเดล ไม่ใช่อธิบายโลก (Explainable AI) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab4-explain.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m2-predictive-modeling/m2-lab4-explain.ipynb) |

### Workshop: มนุษย์ + AI สร้างแบบจำลองพยากรณ์

| Lab | ✏️ ลงมือทำ | ✅ เฉลย |
|---|---|---|
| Workshop 1 · 1: รอบ AI (Gemini สร้างโมเดลเองใน notebook เปล่า) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w1-human-ai-modeling/w1-lab1-ai-round.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w1-human-ai-modeling/w1-lab1-ai-round.ipynb) |
| Workshop 1 · 2: ตัวให้คะแนนกลางและรอบ Data Scientist (เฉลยใช้ชุด B) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w1-human-ai-modeling/w1-lab2-challenge.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w1-human-ai-modeling/w1-lab2-challenge.ipynb) |

### Module 3: การพยากรณ์อนุกรมเวลาด้วย AI

| Lab | ✏️ ลงมือทำ | ✅ เฉลย |
|---|---|---|
| Lab 1: พยากรณ์ภาระงาน เทียบ baseline ด้วย CV ที่เดินตามเวลา | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab1-baselines-cv.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab1-baselines-cv.ipynb) |
| Lab 2: โมเดล ML ตัวเดียวพยากรณ์ 20 สาขา และ feature ที่รู้ล่วงหน้าได้จริง | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab2-ml-exogenous.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab2-ml-exogenous.ipynb) |
| Lab 3: ช่วงพยากรณ์ที่เชื่อได้ ตรวจ coverage ด้วย CV | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab3-uncertainty.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab3-uncertainty.ipynb) |
| Lab 4: ให้ Gemini พยากรณ์และอธิบาย แล้วตรวจด้วยข้อมูล | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab4-ai-interpretation.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m3-forecasting/m3-lab4-ai-interpretation.ipynb) |

### Module 4: การคิดเชิงสาเหตุและการวิเคราะห์ What-if

| Lab | ✏️ ลงมือทำ | ✅ เฉลย |
|---|---|---|
| Lab 1: SMS เตือนนัดทำให้คนไม่มามากขึ้นจริงหรือ (Confounding) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab1-confounding.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab1-confounding.ipynb) |
| Lab 2: วาด causal diagram แล้วเลือกตัวแปรที่ต้องปรับ | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab2-causal-diagrams.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab2-causal-diagrams.ipynb) |
| Lab 3: โปรโมชันเพิ่มยอดขายเท่าไร และแผนไตรมาสหน้า (Scenario Analysis) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab3-promo-scenario.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab3-promo-scenario.ipynb) |
| Lab 4: จำลองนโยบาย SMS ก่อนตัดสินใจ (Exercise) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab4-simulation.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m4-causal-whatif/m4-lab4-simulation.ipynb) |

### Workshop: พยากรณ์และเปรียบเทียบสถานการณ์

| Lab | ✏️ ลงมือทำ | ✅ เฉลย |
|---|---|---|
| Workshop 2 · 1: รอบ AI (Gemini พยากรณ์และเปรียบเทียบแผนเองใน notebook เปล่า) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab1-ai-round.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab1-ai-round.ipynb) |
| Workshop 2 · 2: พยากรณ์ไตรมาสที่ซ่อนไว้ พร้อมช่วง 80% (เฉลยใช้ชุด D) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab2-forecast.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab2-forecast.ipynb) |
| Workshop 2 · 3: เปรียบเทียบ 2 แผนด้วย scenario พร้อมสมมติฐานและช่วง (เฉลยใช้ชุด D) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab3-scenario.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/w2-forecast-scenario/w2-lab3-scenario.ipynb) |

### Module 5: การวิเคราะห์เชิงแนะนำทางเลือก (Prescriptive Analytics)

| Lab | ✏️ ลงมือทำ | ✅ เฉลย |
|---|---|---|
| Lab 1: ควรรับนัดเกินกี่ราย (จากค่าพยากรณ์สู่การตัดสินใจ) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab1-overbooking.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab1-overbooking.ipynb) |
| Lab 2: จัดเจ้าหน้าที่ลงโต๊ะงาน (Optimization: objective และ constraints) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab2-staff-allocation.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab2-staff-allocation.ipynb) |
| Lab 3: ถ้าสต็อกเพิ่ม กำไรเพิ่มเท่าไร (Sensitivity analysis) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab3-sensitivity.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab3-sensitivity.ipynb) |
| Lab 4: แผนจัดเจ้าหน้าที่เดือนหน้า (Exercise) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab4-decision-exercise.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m5-prescriptive/m5-lab4-decision-exercise.ipynb) |

### Module 6: การตัดสินใจด้วย AI ที่อธิบายได้และรับผิดชอบ

| Lab | ✏️ ลงมือทำ | ✅ เฉลย |
|---|---|---|
| Lab 1: ทำไมคำร้องนี้เสี่ยงล่าช้า (SHAP อธิบายรายคำร้อง) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab1-shap.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab1-shap.ipynb) |
| Lab 2: ใครได้โทรเตือน (Fairness และความเสี่ยงของการตัดสินใจ) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab2-fairness.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab2-fairness.ipynb) |
| Lab 3: เรื่องไหนให้คนตรวจ (Human-in-the-loop) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab3-human-review.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab3-human-review.ipynb) |
| Lab 4: เล่าเรื่องจากหลักฐาน (ข้อเสนอที่ไม่เกินหลักฐาน) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab4-evidence-story.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/m6-responsible-decisions/m6-lab4-evidence-story.ipynb) |

### Capstone: AI Decision Intelligence Challenge

| Lab | ✏️ ลงมือทำ | ✅ เฉลย |
|---|---|---|
| Capstone ตัวอย่าง: ส่งจดหมายเตือนธุรกิจไหน และตรวจภาษีรายไหน (ทำครบ 5 ขั้น) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/capstone/cap-lab1-worked-example.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/capstone/cap-lab1-worked-example.ipynb) |
| Capstone ของกลุ่ม: แม่แบบ 5 ขั้น (เฉลยตัวอย่างใช้ชุด A) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/capstone/cap-lab2-team-template.student.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/VRU-AI-SWU/bdi-students/blob/main/capstone/cap-lab2-team-template.ipynb) |

## ข้อมูลที่ใช้

notebook โหลดข้อมูลจากโฟลเดอร์ [`data/`](data/) ผ่าน URL โดยอัตโนมัติ ไม่ต้องดาวน์โหลดเอง
ชุด A–D เป็น **ข้อมูลจำลอง** สำหรับการสอน ไม่ใช่ข้อมูลจริงของหน่วยงานใด ชุด E (PM2.5 เชียงใหม่) มาจาก Open-Meteo ดูรายละเอียดและที่มาใน [`data/README.md`](data/README.md)

## ถ้าติดปัญหา

| อาการ | ลองทำ |
|---|---|
| `NameError` ว่าไม่รู้จักตัวแปร | ยังไม่ได้รัน cell ก่อนหน้า ใช้ **Runtime → Run before** |
| ผลแปลกหลังแก้หลายรอบ | **Runtime → Restart session and run all** |
| Colab ตัดการเชื่อมต่อ | กด **Connect** แล้วรันใหม่จากบนลงล่าง (สำเนาใน Drive ยังอยู่) |
| Gemini ตอบช้าหรือใช้ไม่ได้ชั่วคราว | รอสักครู่แล้วลองใหม่ lab ที่ใช้ Gemini ในโค้ดมีรายงานที่บันทึกไว้ให้ทำต่อได้ |
| cell 🔎 ไม่ผ่าน | อ่านข้อความที่แจ้ง แก้ cell ของคุณหรือของ Gemini แล้วรันซ้ำ |

## License

เนื้อหาใน notebook เผยแพร่ภายใต้ [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) · โค้ดใช้ MIT · ข้อมูลชุด E ใช้ตาม [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) ของ Open-Meteo
