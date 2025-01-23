<html>
<body>
<!--StartFragment--><div class="flex-1 overflow-hidden @container/thread"><div class="h-full"><div class="react-scroll-to-bottom--css-jaxti-79elbk h-full"><div class="react-scroll-to-bottom--css-jaxti-1n7m0yu"><div class="flex flex-col text-sm md:pb-9"><article class="w-full scroll-mb-[var(--thread-trailing-height,150px)] text-token-text-primary focus-visible:outline-2 focus-visible:outline-offset-[-4px]" dir="auto" data-testid="conversation-turn-17" data-scroll-anchor="true"><div class="m-auto text-base py-[18px] px-3 md:px-4 w-full md:px-5 lg:px-4 xl:px-5"><div class="mx-auto flex flex-1 gap-4 text-base md:gap-5 lg:gap-6 md:max-w-3xl"><div class="group/conversation-turn relative flex w-full min-w-0 flex-col agent-turn"><div class="flex-col gap-1 md:gap-3"><div class="flex max-w-full flex-col flex-grow"><div data-message-author-role="assistant" data-message-id="60957b2a-74dd-493b-91ee-d9c4762413cc" dir="auto" class="min-h-8 text-message flex w-full flex-col items-end gap-2 whitespace-normal break-words text-start [.text-message+&amp;]:mt-5" data-message-model-slug="gpt-4o-mini"><div class="flex w-full flex-col gap-1 empty:hidden first:pt-[3px]"><div class="markdown prose w-full break-words dark:prose-invert light"><h3><strong>Wiki: MLOps Loan Prediction Model Deployment</strong></h3><hr><h4><strong>1. Overview</strong></h4><p>This project demonstrates how to deploy a machine learning model for predicting loan approval using an MLOps pipeline. The model is trained on a dataset containing various features related to loan applicants (e.g., gender, marital status, income) and predicts whether the loan application is approved or not.</p><p>The application is built using <strong>Flask</strong> for API development and is deployed to <strong>Render Cloud</strong> for scalability and availability.</p><hr><h4><strong>2. Features</strong></h4><ul><li><strong>Loan Prediction Model</strong>: Machine learning model trained to predict loan approval status based on applicant data.</li><li><strong>Flask API</strong>: Lightweight API built with Flask to serve predictions.</li><li><strong>CI/CD Pipeline</strong>: Automated deployment process using GitHub Actions for continuous integration and deployment.</li><li><strong>Containerization</strong>: Docker container to ensure the environment is consistent across all stages of development and deployment.</li><li><strong>Cloud Deployment</strong>: Deployed on <strong>Render Cloud</strong> for scalable hosting.</li></ul><hr><h4><strong>3. Technology Stack</strong></h4><ul><li><p><strong>Machine Learning</strong>:</p><ul><li>Python</li><li>scikit-learn (for model training)</li><li>joblib (for model serialization)</li></ul></li><li><p><strong>Backend</strong>:</p><ul><li>Flask (for API)</li></ul></li><li><p><strong>Deployment</strong>:</p><ul><li>Docker</li><li>Render Cloud (for cloud deployment)</li></ul></li><li><p><strong>CI/CD</strong>:</p><ul><li>GitHub Actions</li></ul></li></ul><hr><h4><strong>4. Dataset Overview</strong></h4><p>The dataset used in this project contains the following features:</p>
Feature | Description


Loan_ID | Unique ID for each loan

Gender | Applicant's gender (Male/Female)

Married | Marital status (Yes/No)

Dependents | Number of dependents

Education | Applicant's education level (Graduate/Not Graduate)

Self_Employed | Whether the applicant is self-employed (Yes/No)

ApplicantIncome | Income of the applicant

CoapplicantIncome | Income of the coapplicant

LoanAmount | Amount of loan requested

Loan_Amount_Term | Term of the loan in months

Credit_History | Credit history (1.0 if positive, 0.0 if negative)

Property_Area | Area of the property (Urban/Rural/Semiurban)

Loan_Status | Target variable (Y: Loan Approved, N: Loan Not Approved)

<hr><h4><strong>5. Model Training</strong></h4><p>The machine learning model is trained using the dataset. The training script (<code>train_model.py</code>) performs the following steps:</p><ol><li><strong>Data Preprocessing</strong>: Handle missing values, encode categorical features, and scale numerical features.</li><li><strong>Model Selection</strong>: A classification model (e.g., Logistic Regression, Random Forest, etc.) is selected.</li><li><strong>Training</strong>: The model is trained on the preprocessed data.</li><li><strong>Model Serialization</strong>: The trained model is saved to a file using <code>joblib</code> or <code>pickle</code> for later use in the API.</li></ol><hr><h4><strong>6. Flask API</strong></h4><p>The Flask API exposes an endpoint (<code>/predict</code>) to allow users to send applicant data and receive loan prediction results.</p><ul><li><p><strong>Endpoint</strong>: <code>/predict</code></p></li><li><p><strong>Method</strong>: POST</p></li><li><p><strong>Request Body</strong> (JSON):</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">json</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-json"><span class="hljs-punctuation">{</span>
  <span class="hljs-attr">"Gender"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"Male"</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"Married"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"Yes"</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"Dependents"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">1</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"Education"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"Graduate"</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"Self_Employed"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"No"</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"ApplicantIncome"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">4583</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"CoapplicantIncome"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">1508</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"LoanAmount"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">128</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"Loan_Amount_Term"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">360</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"Credit_History"</span><span class="hljs-punctuation">:</span> <span class="hljs-number">1.0</span><span class="hljs-punctuation">,</span>
  <span class="hljs-attr">"Property_Area"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"Rural"</span>
<span class="hljs-punctuation">}</span>
</code></div></div></pre></li>