# ruleengine-ai
AI-powered business rules automation and validation platform.
function analyzeRule(){
function analyzeRule(){
  const rule = document.getElementById("rule").value.trim();
  const result = document.getElementById("result");

  if(!rule){
    result.textContent = "Please enter a business rule first.";
    return;
  }

  const days = rule.match(/(\d+)\s*days?/i);
  const amount = rule.match(/(\d+(?:\.\d+)?)\s*(USD|PKR|EUR|GBP|\$)/i);

  const hasCondition = /\b(if|when|unless|before|after|within|provided that)\b/i.test(rule);
  const hasAction = /\b(must|shall|required|can|cannot|should|may|will)\b/i.test(rule);

  let checks = [];

  checks.push({
    name: "Rule text",
    status: "PASS",
    detail: "Rule received successfully."
  });

  checks.push({
    name: "Time limit",
    status: days ? "PASS" : "REVIEW",
    detail: days ? days[1] + " days detected." : "No time limit detected."
  });

  checks.push({
    name: "Condition",
    status: hasCondition ? "PASS" : "REVIEW",
    detail: hasCondition ? "A condition was detected." : "No clear condition detected."
  });

  checks.push({
    name: "Required action",
    status: hasAction ? "PASS" : "REVIEW",
    detail: hasAction ? "An action or permission was detected." : "No clear action detected."
  });

  if(amount){
    checks.push({
      name: "Amount",
      status: "PASS",
      detail: amount[0] + " detected."
    });
  }

  result.textContent =
    "RULEENGINE AI — VALIDATION RESULTS\n\n" +
    "Original rule:\n" + rule + "\n\n" +
    checks.map(c => c.status + " | " + c.name + "\n" + c.detail).join("\n\n") +
    "\n\nEngine version: 0.2\n" +
    "Note: These are preliminary text checks, not a legal or business compliance decision.";
    
}<button onclick="analyzeRule()">Analyze Rule</button>
<button onclick="analyzeRule()">Analyze Rule</button>

<h3>Test Business Activity</h3>
<p>Enter an activity to compare it with your business rule.</p>

<textarea id="activity" placeholder="Example: Customer requested a refund after 20 days."></textarea>

<br>
history.prepend(entry);

const savedHistory = JSON.parse(
  localStorage.getItem("ruleEngineHistory") || "[]"
);

savedHistory.unshift({
  date: new Date().toLocaleString(),
  activity: activity,
  result: ruleDays && activityDays
    ? (Number(activityDays[1]) <= Number(ruleDays[1]) ? "PASS" : "FAIL")
    : "REVIEW"
});

localStorage.setItem(
  "ruleEngineHistory",
  JSON.stringify(savedHistory)
);


<button onclick="clearRuleHistory()">Clear History</button>

function analyzeRule(){

function testActivity(){
  const rule = document.getElementById("rule").value.trim();
  const activity = document.getElementById("activity").value.trim();
  const output = document.getElementById("activityResult");

  if(!rule || !activity){
    output.textContent = "Please enter both a business rule and an activity.";
    return;
  }

  const ruleDays = rule.match(/(\d+)\s*days?/i);
  const activityDays = activity.match(/(\d+)\s*days?/i);

  if(ruleDays && activityDays){
    const allowed = Number(activityDays[1]) <= Number(ruleDays[1]);

    output.textContent =
      "ACTIVITY TEST RESULT\n\n" +
      "Business rule: " + rule + "\n" +
      "Business activity: " + activity + "\n\n" +
      "Result: " + (allowed ? "PASS — Within the time limit." : "FAIL — Outside the time limit.") +
      "\n\nEngine version: 0.3\n" +
      "Note: This is a preliminary time-limit check, not a complete compliance decision.";
  } else {
    output.textContent =
      "REVIEW REQUIRED\n\n" +
      "The engine could not compare a clear time limit. Manual review is required.";
  }
<div id="activityResult"></div>

<h3>Rule History</h3>

<div class="panel">
  <h3>Testing Dashboard</h3>
  <p>Total Tests: <strong id="totalTests">0</strong></p>
  <p>Passed: <strong id="passedTests">0</strong></p>
  <p>Failed: <strong id="failedTests">0</strong></p>
</div>
No rules tested yet.
</div>
function testActivity(){
output.textContent =

const history = document.getElementById("ruleHistory");

const entry = document.createElement("p");
entry.textContent =
  new Date().toLocaleString() +
  " | " + activity +
  " | " + (ruleDays && activityDays
    ? (Number(activityDays[1]) <= Number(ruleDays[1]) ? "PASS" : "FAIL")
    : "REVIEW");

history.prepend(entry);

const emptyMessage = history.querySelector("p");
if(emptyMessage && emptyMessage.textContent === "No rules tested yet."){
  emptyMessage.remove();
}
</script
  
function loadRuleHistory(){
  const history = document.getElementById("ruleHistory");
  const saved = JSON.parse(
    localStorage.getItem("ruleEngineHistory") || "[]"
  );

  history.innerHTML = "";

  if(saved.length === 0){
    history.textContent = "No rules tested yet.";
    return;
  }

  saved.forEach(item => {
    const entry = document.createElement("p");
    entry.textContent =
      item.date + " | " +
      item.activity + " | " +
      item.result;
    history.appendChild(entry);
  });
}

loadRuleHistory();
saved.forEach(item => {

document.getElementById("totalTests").textContent = saved.length;

document.getElementById("passedTests").textContent =
  saved.filter(item => item.result === "PASS").length;

document.getElementById("failedTests").textContent =
  saved.filter(item => item.result === "FAIL").length;


<label for="ruleCategory">Rule Category</label>
<select id="ruleCategory">
  <option value="Refund">Refund Rules</option>
  <option value="Payment">Payment Rules</option>
  <option value="Delivery">Delivery Rules</option>
  <option value="Customer">Customer Rules</option>
  <option value="Custom">Custom Rules</option>
</select>
