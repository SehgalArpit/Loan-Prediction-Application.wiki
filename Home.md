<html>
<body>
<!--StartFragment--><div class="flex-1 overflow-hidden @container/thread"><div class="h-full"><div class="react-scroll-to-bottom--css-jaxti-79elbk h-full"><div class="react-scroll-to-bottom--css-jaxti-1n7m0yu"><div class="flex flex-col text-sm md:pb-9"><article class="w-full scroll-mb-[var(--thread-trailing-height,150px)] text-token-text-primary focus-visible:outline-2 focus-visible:outline-offset-[-4px]" dir="auto" data-testid="conversation-turn-17" data-scroll-anchor="true"><div class="m-auto text-base py-[18px] px-3 md:px-4 w-full md:px-5 lg:px-4 xl:px-5"><div class="mx-auto flex flex-1 gap-4 text-base md:gap-5 lg:gap-6 md:max-w-3xl"><div class="group/conversation-turn relative flex w-full min-w-0 flex-col agent-turn"><div class="flex-col gap-1 md:gap-3"><div class="flex max-w-full flex-col flex-grow"><div data-message-author-role="assistant" data-message-id="60957b2a-74dd-493b-91ee-d9c4762413cc" dir="auto" class="min-h-8 text-message flex w-full flex-col items-end gap-2 whitespace-normal break-words text-start [.text-message+&amp;]:mt-5" data-message-model-slug="gpt-4o-mini"><div class="flex w-full flex-col gap-1 empty:hidden first:pt-[3px]"><div class="markdown prose w-full break-words dark:prose-invert light"><h3><strong>Wiki: MLOps Loan Prediction Model Deployment</strong></h3><hr><h4><strong>1. Overview</strong></h4><p>This project demonstrates how to deploy a machine learning model for predicting loan approval using an MLOps pipeline. The model is trained on a dataset containing various features related to loan applicants (e.g., gender, marital status, income) and predicts whether the loan application is approved or not.</p><p>The application is built using <strong>Flask</strong> for API development and is deployed to <strong>Render Cloud</strong> for scalability and availability.</p><hr><h4><strong>2. Features</strong></h4><ul><li><strong>Loan Prediction Model</strong>: Machine learning model trained to predict loan approval status based on applicant data.</li><li><strong>Flask API</strong>: Lightweight API built with Flask to serve predictions.</li><li><strong>CI/CD Pipeline</strong>: Automated deployment process using GitHub Actions for continuous integration and deployment.</li><li><strong>Containerization</strong>: Docker container to ensure the environment is consistent across all stages of development and deployment.</li><li><strong>Cloud Deployment</strong>: Deployed on <strong>Render Cloud</strong> for scalable hosting.</li></ul><hr><h4><strong>3. Technology Stack</strong></h4><ul><li><p><strong>Machine Learning</strong>:</p><ul><li>Python</li><li>scikit-learn (for model training)</li><li>joblib (for model serialization)</li></ul></li><li><p><strong>Backend</strong>:</p><ul><li>Flask (for API)</li></ul></li><li><p><strong>Deployment</strong>:</p><ul><li>Docker</li><li>Render Cloud (for cloud deployment)</li></ul></li><li><p><strong>CI/CD</strong>:</p><ul><li>GitHub Actions</li></ul></li></ul><hr><h4><strong>4. Dataset Overview</strong></h4><p>The dataset used in this project contains the following features:</p>
Feature | Description
-- | --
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
</code></div></div></pre></li><li><p><strong>Response</strong> (JSON):</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">json</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-json"><span class="hljs-punctuation">{</span>
  <span class="hljs-attr">"Loan_Status"</span><span class="hljs-punctuation">:</span> <span class="hljs-string">"N"</span>
<span class="hljs-punctuation">}</span>
</code></div></div></pre></li></ul><p>The Flask app listens on <code>http://127.0.0.1:5000/</code> for local development and is hosted on <strong>Render Cloud</strong> for live production.</p><hr><h4><strong>7. Deployment Instructions</strong></h4><h5><strong>Local Development Setup</strong></h5><ol><li><p><strong>Clone the repository</strong>:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">git <span class="hljs-built_in">clone</span> https://github.com/yourusername/loan-prediction-mops.git
<span class="hljs-built_in">cd</span> loan-prediction-mops
</code></div></div></pre></li><li><p><strong>Create a virtual environment</strong>:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">python3 -m venv venv
<span class="hljs-built_in">source</span> venv/bin/activate   <span class="hljs-comment"># On Windows, use venv\Scripts\activate</span>
</code></div></div></pre></li><li><p><strong>Install dependencies</strong>:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">pip install -r requirements.txt
</code></div></div></pre></li><li><p><strong>Run the Flask API locally</strong>:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">python app.py
</code></div></div></pre></li></ol><h5><strong>Dockerize the Application</strong></h5><p>For consistency across environments, the application can be containerized with Docker.</p><ol><li><p><strong>Build the Docker image</strong>:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">docker build -t loan-prediction-app .
</code></div></div></pre></li><li><p><strong>Run the Docker container</strong>:</p><pre class="!overflow-visible"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary dark:bg-gray-950"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none">bash</div><div class="sticky top-9 md:top-[5.75rem]"><div class="absolute bottom-0 right-2 flex h-9 items-center"><div class="flex items-center rounded bg-token-sidebar-surface-primary px-2 font-sans text-xs text-token-text-secondary dark:bg-token-main-surface-secondary"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-bash">docker run -p 5000:5000 loan-prediction-app
</code></div></div></pre></li></ol><h5><strong>Cloud Deployment on Render</strong></h5><ol><li><strong>Push your code to GitHub</strong>.</li><li><strong>Connect your GitHub repository to Render Cloud</strong> and follow the Render dashboard instructions for setting up the deployment.</li><li><strong>Render Cloud</strong> will automatically build and deploy your Flask API, making it accessible via the URL provided by Render.</li></ol><hr><h4><strong>8. Live Application</strong></h4><p>The live loan prediction model is deployed on Render Cloud and can be accessed through the following link:</p><p><a rel="noopener" target="_new" href="https://loan-prediction-application.onrender.com/"><span>Loan</span><span> Prediction</span><span> Application</span></a></p><hr><h4><strong>9. CI/CD Pipeline</strong></h4><p>The project uses <strong>GitHub Actions</strong> to automate the CI/CD pipeline. The pipeline includes:</p><ol><li><strong>Build Stage</strong>: Packages the application and installs dependencies.</li><li><strong>Test Stage</strong>: Runs unit tests and validation checks.</li><li><strong>Deploy Stage</strong>: Deploys the application to Render Cloud upon successful tests.</li></ol><p>You can view the pipeline status in the <strong>Actions</strong> tab of the GitHub repository.</p><hr><h4><strong>10. Contributing</strong></h4><p>We welcome contributions to improve and extend the functionality of the loan prediction model. To contribute:</p><ol><li>Fork the repository.</li><li>Create a feature branch.</li><li>Submit a pull request after making your changes.</li></ol><p>Please ensure your code is well-documented and adheres to the style guide before submitting a pull request.</p><hr><h4><strong>11. License</strong></h4><p>This project is licensed under the MIT License. See the <a rel="noopener"><span>LICENSE</span></a> file for more details.</p><hr><p>This is an overview of the <strong>MLOps Loan Prediction Model Deployment</strong> project. For any questions or issues, feel free to reach out via GitHub Issues or by contacting the project maintainers.</p><hr><p>You can use this structure for creating a <strong>Wiki page</strong> on your GitHub repository. Just follow these sections, adapt to your repository’s needs, and you should have a comprehensive guide for users and developers to understand and interact with the project.</p></div></div></div></div><div class="mb-2 flex gap-3 empty:hidden -ml-2"><div class="items-center justify-start rounded-xl p-1 flex"><div class="flex items-center"><span class="" data-state="closed"><button class="rounded-lg text-token-text-secondary hover:bg-token-main-surface-secondary" aria-label="Copy" data-testid="copy-turn-action-button"><span class="flex h-[30px] w-[30px] items-center justify-center"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></span></button></span><span class="hidden"></span></div></div></div><div class="pr-2 lg:pr-0"></div><div class="mt-3 w-full empty:hidden"><div class="text-center"></div></div></div><div class="absolute"><span class="" data-state="closed"><button class="btn relative btn-secondary btn-small shadow-lg"><div class="flex items-center justify-center"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md"><path d="M7.5 13.25C7.98703 13.25 8.45082 13.1505 8.87217 12.9708C8.46129 14.0478 7.62459 15.5792 6.35846 15.76C5.81173 15.8382 5.43183 16.3447 5.50993 16.8914C5.58804 17.4382 6.09457 17.8181 6.6413 17.7399C9.19413 17.3753 10.7256 14.4711 11.169 12.1909C11.4118 10.942 11.3856 9.58095 10.8491 8.44726C10.2424 7.16517 8.92256 6.24402 7.48508 6.25001C5.55895 6.25805 4 7.82196 4 9.74998C4 11.683 5.567 13.25 7.5 13.25Z" fill="currentColor"></path><path d="M16.18 13.25C16.667 13.25 17.1308 13.1505 17.5522 12.9708C17.1413 14.0478 16.3046 15.5792 15.0385 15.76C14.4917 15.8382 14.1118 16.3447 14.1899 16.8914C14.268 17.4382 14.7746 17.8181 15.3213 17.7399C17.8741 17.3753 19.4056 14.4711 19.849 12.1909C20.0918 10.942 20.0656 9.58095 19.5291 8.44726C18.9224 7.16517 17.6026 6.24402 16.1651 6.25001C14.2389 6.25805 12.68 7.82196 12.68 9.74998C12.68 11.683 14.247 13.25 16.18 13.25Z" fill="currentColor"></path></svg></div></button></span></div></div></div></div></article></div></div></div></div></div><div class="md:pt-0 dark:border-white/20 md:border-transparent md:dark:border-transparent w-full"><div><div class="m-auto text-base px-3 md:px-4 w-full md:px-5 lg:px-4 xl:px-5"><div class="mx-auto flex flex-1 gap-4 text-base md:gap-5 lg:gap-6 md:max-w-3xl"><div class="flex justify-center"></div><form class="w-full" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-:rf:" data-state="closed"><div class="relative flex h-full max-w-full flex-1 flex-col"><div class="absolute bottom-full left-0 right-0 z-20"></div><div class="group relative flex w-full items-center"><div class="w-full"><div id="composer-background" class="flex w-full cursor-text flex-col rounded-3xl px-2.5 py-1 transition-colors contain-inline-size bg-[#f4f4f4] dark:bg-token-main-surface-secondary"><div class="flex min-h-[44px] items-start pl-2"><div class="min-w-0 max-w-full flex-1"><div class=""><div class="_prosemirror-parent_cy42l_1 text-token-text-primary max-h-[25dvh] max-h-52 overflow-auto default-browser"><textarea class="block h-10 w-full resize-none border-0 bg-transparent px-0 py-2 text-token-text-primary placeholder:text-token-text-secondary" placeholder="Message ChatGPT" data-virtualkeyboard="true"></textarea><script nonce="">window.__oai_logHTML?window.__oai_logHTML():window.__oai_SSR_HTML=window.__oai_SSR_HTML||Date.now();requestAnimationFrame((function(){window.__oai_logTTI?window.__oai_logTTI():window.__oai_SSR_TTI=window.__oai_SSR_TTI||Date.now()}))</script><div contenteditable="true" translate="no" class="ProseMirror" id="prompt-textarea" data-virtualkeyboard="true"><p data-placeholder="Message ChatGPT" class="placeholder"><br class="ProseMirror-trailingBreak"></p></div></div></div></div><div class="w-[32px] pt-1"></div></div><div class="flex h-[44px] items-center justify-between"><div class="flex gap-x-1 text-token-text-primary"><div><div class="relative"><div class="relative"><div class="flex flex-col"><input multiple="" tabindex="-1" class="hidden" type="file"><span class="hidden"></span><button type="button" id="radix-:rl:" aria-haspopup="menu" aria-expanded="false" data-state="closed" class="text-token-text-primary border border-transparent inline-flex items-center justify-center gap-1 rounded-lg text-sm dark:transparent dark:bg-transparent leading-none outline-none cursor-pointer hover:bg-token-main-surface-secondary dark:hover:bg-token-main-surface-secondary focus-visible:bg-token-main-surface-secondary radix-state-active:text-token-text-secondary radix-disabled:cursor-auto radix-disabled:bg-transparent radix-disabled:text-token-text-tertiary dark:radix-disabled:bg-transparent m-0 h-0 w-0 border-none bg-transparent p-0"></button><span class="flex" data-state="closed"><button disabled="" aria-disabled="true" aria-label="Attach files is unavailable" class="flex items-center justify-center h-8 w-8 rounded-lg rounded-bl-xl text-token-text-primary dark:text-white focus-visible:outline-black dark:focus-visible:outline-white opacity-30"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M9 7C9 4.23858 11.2386 2 14 2C16.7614 2 19 4.23858 19 7V15C19 18.866 15.866 22 12 22C8.13401 22 5 18.866 5 15V9C5 8.44772 5.44772 8 6 8C6.55228 8 7 8.44772 7 9V15C7 17.7614 9.23858 20 12 20C14.7614 20 17 17.7614 17 15V7C17 5.34315 15.6569 4 14 4C12.3431 4 11 5.34315 11 7V15C11 15.5523 11.4477 16 12 16C12.5523 16 13 15.5523 13 15V9C13 8.44772 13.4477 8 14 8C14.5523 8 15 8.44772 15 9V15C15 16.6569 13.6569 18 12 18C10.3431 18 9 16.6569 9 15V7Z" fill="currentColor"></path></svg></button></span><div type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-:ro:" data-state="closed"></div></div></div></div></div></div><div class="flex gap-x-1"><div><span class="" data-state="closed"><button disabled="" aria-label="Send prompt" data-testid="send-button" class="flex h-8 w-8 items-center justify-center rounded-full transition-colors hover:opacity-70 focus-visible:outline-none focus-visible:outline-black disabled:text-[#f4f4f4] disabled:hover:opacity-100 dark:focus-visible:outline-white disabled:dark:bg-token-text-quaternary dark:disabled:text-token-main-surface-secondary bg-black text-white dark:bg-white dark:text-black disabled:bg-[#D7D7D7]"><svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-2xl"><path fill-rule="evenodd" clip-rule="evenodd" d="M15.1918 8.90615C15.6381 8.45983 16.3618 8.45983 16.8081 8.90615L21.9509 14.049C22.3972 14.4953 22.3972 15.2189 21.9509 15.6652C21.5046 16.1116 20.781 16.1116 20.3347 15.6652L17.1428 12.4734V22.2857C17.1428 22.9169 16.6311 23.4286 15.9999 23.4286C15.3688 23.4286 14.8571 22.9169 14.8571 22.2857V12.4734L11.6652 15.6652C11.2189 16.1116 10.4953 16.1116 10.049 15.6652C9.60265 15.2189 9.60265 14.4953 10.049 14.049L15.1918 8.90615Z" fill="currentColor"></path></svg></button></span></div></div></div></div></div></div></div></form></div></div><div class="relative w-full px-2 py-2 text-center text-xs text-token-text-secondary empty:hidden md:px-[60px]"><div class="min-h-4"><div>Ch</div></div></div></div></div><!--EndFragment-->
</body>
</html>
Wiki: MLOps Loan Prediction Model Deployment
1. Overview
This project demonstrates how to deploy a machine learning model for predicting loan approval using an MLOps pipeline. The model is trained on a dataset containing various features related to loan applicants (e.g., gender, marital status, income) and predicts whether the loan application is approved or not.

The application is built using Flask for API development and is deployed to Render Cloud for scalability and availability.

2. Features
Loan Prediction Model: Machine learning model trained to predict loan approval status based on applicant data.
Flask API: Lightweight API built with Flask to serve predictions.
CI/CD Pipeline: Automated deployment process using GitHub Actions for continuous integration and deployment.
Containerization: Docker container to ensure the environment is consistent across all stages of development and deployment.
Cloud Deployment: Deployed on Render Cloud for scalable hosting.
3. Technology Stack
Machine Learning:

Python
scikit-learn (for model training)
joblib (for model serialization)
Backend:

Flask (for API)
Deployment:

Docker
Render Cloud (for cloud deployment)
CI/CD:

GitHub Actions
4. Dataset Overview
The dataset used in this project contains the following features:

Feature	Description
Loan_ID	Unique ID for each loan
Gender	Applicant's gender (Male/Female)
Married	Marital status (Yes/No)
Dependents	Number of dependents
Education	Applicant's education level (Graduate/Not Graduate)
Self_Employed	Whether the applicant is self-employed (Yes/No)
ApplicantIncome	Income of the applicant
CoapplicantIncome	Income of the coapplicant
LoanAmount	Amount of loan requested
Loan_Amount_Term	Term of the loan in months
Credit_History	Credit history (1.0 if positive, 0.0 if negative)
Property_Area	Area of the property (Urban/Rural/Semiurban)
Loan_Status	Target variable (Y: Loan Approved, N: Loan Not Approved)
5. Model Training
The machine learning model is trained using the dataset. The training script (train_model.py) performs the following steps:

Data Preprocessing: Handle missing values, encode categorical features, and scale numerical features.
Model Selection: A classification model (e.g., Logistic Regression, Random Forest, etc.) is selected.
Training: The model is trained on the preprocessed data.
Model Serialization: The trained model is saved to a file using joblib or pickle for later use in the API.
6. Flask API
The Flask API exposes an endpoint (/predict) to allow users to send applicant data and receive loan prediction results.

Endpoint: /predict

Method: POST

Request Body (JSON):

json
Copy
{
  "Gender": "Male",
  "Married": "Yes",
  "Dependents": 1,
  "Education": "Graduate",
  "Self_Employed": "No",
  "ApplicantIncome": 4583,
  "CoapplicantIncome": 1508,
  "LoanAmount": 128,
  "Loan_Amount_Term": 360,
  "Credit_History": 1.0,
  "Property_Area": "Rural"
}
Response (JSON):

json
Copy
{
  "Loan_Status": "N"
}
The Flask app listens on http://127.0.0.1:5000/ for local development and is hosted on Render Cloud for live production.

7. Deployment Instructions
Local Development Setup
Clone the repository:

bash
Copy
git clone https://github.com/yourusername/loan-prediction-mops.git
cd loan-prediction-mops
Create a virtual environment:

bash
Copy
python3 -m venv venv
source venv/bin/activate   # On Windows, use venv\Scripts\activate
Install dependencies:

bash
Copy
pip install -r requirements.txt
Run the Flask API locally:

bash
Copy
python app.py
Dockerize the Application
For consistency across environments, the application can be containerized with Docker.

Build the Docker image:

bash
Copy
docker build -t loan-prediction-app .
Run the Docker container:

bash
Copy
docker run -p 5000:5000 loan-prediction-app
Cloud Deployment on Render
Push your code to GitHub.
Connect your GitHub repository to Render Cloud and follow the Render dashboard instructions for setting up the deployment.
Render Cloud will automatically build and deploy your Flask API, making it accessible via the URL provided by Render.
8. Live Application
The live loan prediction model is deployed on Render Cloud and can be accessed through the following link:

[Loan Prediction Application](https://loan-prediction-application.onrender.com/)

9. CI/CD Pipeline
The project uses GitHub Actions to automate the CI/CD pipeline. The pipeline includes:

Build Stage: Packages the application and installs dependencies.
Test Stage: Runs unit tests and validation checks.
Deploy Stage: Deploys the application to Render Cloud upon successful tests.
You can view the pipeline status in the Actions tab of the GitHub repository.
