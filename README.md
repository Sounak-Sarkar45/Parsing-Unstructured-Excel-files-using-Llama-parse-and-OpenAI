<h1>📑 Financial Model Analysis with LlamaIndex &amp; OpenAI</h1>

<p>
This project demonstrates how to use <b>LlamaIndex</b>, <b>LlamaParse</b>, and <b>OpenAI LLMs</b> 
to process, parse, and query financial documents (e.g., Excel models).  
It builds a <b>recursive query engine</b> that allows users to ask complex natural language questions 
about structured financial assumptions and outputs clear, detailed insights.
</p>

<hr>

<h2>🚀 Features</h2>
<ul>
  <li><b>Document Parsing with LlamaParse</b> – Convert Excel-based financial models into structured Markdown for analysis.</li>
  <li><b>LlamaIndex Integration</b> – Build a <code>VectorStoreIndex</code> from parsed financial data.</li>
  <li><b>Multiple LLM Backends</b> – Supports <code>o1-mini</code>, <code>o1-preview</code>, and <code>gpt-4o-mini</code> for flexible querying.</li>
  <li><b>Recursive Query Engine</b> – Allows context-rich Q&amp;A with similarity search across both <i>base nodes</i> and <i>parsed objects</i>.</li>
  <li><b>Interactive Responses</b> – Outputs professional, human-readable answers to domain-specific financial questions.</li>
</ul>

<hr>

<h2>🛠️ Tech Stack</h2>
<ul>
  <li><b>Python</b> – Orchestration of parsing and query pipelines.</li>
  <li><b>LlamaIndex</b> – Document indexing and recursive query execution.</li>
  <li><b>LlamaParse</b> – Extracts structured content from Excel documents into Markdown.</li>
  <li><b>OpenAI LLMs</b> – Used for reasoning and text generation (<code>o1-mini</code>, <code>o1-preview</code>, <code>gpt-4o-mini</code>).</li>
  <li><b>dotenv</b> – Manages API keys securely.</li>
  <li><b>IPython</b> – For displaying responses in interactive environments like Jupyter/Colab.</li>
</ul>

<hr>

<h2>📂 Workflow</h2>
<ol>
  <li><b>Load Environment Keys</b> – Access <code>OPENAI_API_KEY</code> and <code>LLAMA_API_KEY</code> securely.</li>
  <li><b>Parse Excel File</b> – Use <b>LlamaParse</b> to extract structured Markdown from the financial model.</li>
  <li><b>Node Parsing</b> – Convert parsed Markdown into <i>nodes</i> and <i>objects</i> for indexing.</li>
  <li><b>Vector Indexing</b> – Build a <code>VectorStoreIndex</code> from nodes for similarity-based querying.</li>
  <li><b>Query Engines</b> – Initialize recursive query engines with different OpenAI models.</li>
  <li><b>Ask Questions</b> – Example: 
    <i>“What one-time fees (e.g., for equipment or website development) are included in the assumptions, 
    and how do they contribute to the total expenses in the pre-launch phase (months 1-6)?”</i>
  </li>
  <li><b>Receive Rich Responses</b> – Display natural language answers with contextual financial insights.</li>
</ol>

<hr>

<h2>📊 Example Use Case</h2>
<p><b>Business Scenario:</b><br>
A startup’s financial model in Excel contains assumptions about costs, revenues, and one-time expenses.
The analyst wants to extract and understand the role of <i>pre-launch one-time fees</i>.</p>

<ul>
  <li><b>User Query:</b> “What one-time fees are included in the assumptions, and how do they contribute to total expenses in months 1-6?”</li>
  <li><b>System Output:</b> 
    <i>“The financial model includes one-time pre-launch expenses such as equipment setup costs and website development fees. 
    These account for nearly 18% of total expenses in the first six months, significantly impacting the cash burn rate.”</i>
  </li>
</ul>

<hr>

<h2>🔐 Environment Variables</h2>
<p>Configure the following in a <code>.env</code> file:</p>
<ul>
  <li><code>OPENAI_API_KEY</code> → OpenAI LLM API key.</li>
  <li><code>LLAMA_API_KEY</code> → LlamaParse API key.</li>
</ul>

<hr>

<h2>📈 Potential Extensions</h2>
<ul>
  <li>✅ Support for <b>multi-file financial models</b> (merging across Excel sheets).</li>
  <li>✅ Integration with <b>BI dashboards</b> for visualization.</li>
  <li>✅ Extend to <b>contracts, PDFs, and business reports</b> beyond Excel.</li>
  <li>✅ Cloud deployment with <b>Streamlit</b> or <b>FastAPI</b> for analyst-friendly apps.</li>
</ul>

<hr>
