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
<button onclick="testActivity()">Test Activity</button>

<div id="activityResult"></div>

