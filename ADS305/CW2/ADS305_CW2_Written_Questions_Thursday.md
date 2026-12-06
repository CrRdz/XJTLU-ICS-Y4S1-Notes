# ADS305 CW2: Written Questions (Thursday Group)

Open this file in PyCharm. It is a plain text file, so anything you type into it is kept exactly as you typed it. You do not need to format it.

Answer both questions; each is worth 15 marks (30 marks in total). All questions refer to the PineTrail Campervans scenario and data in the CW2 data brief. Show your working for every calculation.

Type your answers in this file, on the blank lines under each ANSWER marker. Do not change or delete the ANSWER markers: they are how your answers are found when the paper is marked. When you have finished, save this file into your Downloads folder as `CW2_<your student ID>_answers.md`, then upload it to Learning Mall with your code and your predictions. Inside Safe Exam Browser the upload window can only see Downloads, so a file saved anywhere else cannot be submitted.

---

Student ID:

Name:

Lab group:


## Question 1: Your modelling workflow (15 marks)

### (a)  [3 marks]

A classmate trained their week-10 baseline on the 50 sample rows, then tested it on the same 50 rows and got 100% accuracy. Explain why this result is misleading, and how the week-12 files let you measure performance properly.

ANSWER 1(a):




### (b)  [4 marks]

List the main steps of your week-12 workflow, from loading `cw2_train.csv` to uploading your predictions to Learning Mall, and say which file is used at each step.

ANSWER 1(b):




### (c)  [4 marks]

About one in three reservations is cancelled. Explain why a model that predicts "picked up" for every reservation still reaches about 67% accuracy, and give two ways to deal with this imbalance when training or evaluating your model.

ANSWER 1(c):




### (d)  [2 marks]

A teammate adds a column `vehicle_assigned`, set to 1 when a specific campervan is allocated to a reservation 48 hours before pickup, and validation F1 jumps to 0.97. Explain why this column must not be used for predictions made at booking time.

ANSWER 1(d):




### (e)  [2 marks]

Name one hyperparameter you tuned, or would tune, for your model, and explain how you chose its value.

ANSWER 1(e):




## Question 2: Working with bigger data (15 marks)

PineTrail's nationwide booking platform now receives about 2 million new reservations per day. In the CW2 CSV format, each reservation takes about 78 bytes.

### (a)  [3 marks]

Estimate the size of one day and of one year of reservations in CSV format. Show your working.

ANSWER 2(a):




### (b)  [4 marks]

Give two advantages of storing this data in a columnar format such as Parquet instead of CSV, and suggest how to organise (partition) the files.

ANSWER 2(b):




### (c)  [5 marks]

Using the cancellation rate for each `vehicle_class` as an example, explain how a MapReduce or Spark job computes the result across many machines (map, shuffle and reduce).

ANSWER 2(c):




### (d)  [3 marks]

PineTrail wants to decide whether to ask for a deposit as soon as a customer books. Explain the difference between batch prediction and real-time prediction, and say which one suits this decision.

ANSWER 2(d):




---

End of questions. Save this file into your Downloads folder as `CW2_<your student ID>_answers.md` and upload it to Learning Mall.
