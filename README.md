# HostWebsiteViaExecutingScriptViaEc2
Host Static Website Via Executing Script Via Ec2

```bash

#!/bin/bash
set -e

# -------- CONFIG --------
AMI_ID="ami-0c02fb55956c7d316"       # Amazon Linux 2 in us-east-1
INSTANCE_TYPE="t2.micro"
KEY_NAME="yes"                        # Key pair name (without .pem)
KEY_FILE="./yes.pem"                  # Path to PEM file
SECURITY_GROUP_ID="sg-0b811550049a2598b"
SUBNET_ID="subnet-xxxxxxxx"           # Must be in same VPC as Security Group
REGION="us-east-1"
# ------------------------

# Ensure PEM permissions are correct
chmod 400 "$KEY_FILE"

# -------- LAUNCH INSTANCE --------
echo "🚀 Launching EC2 instance..."
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id $AMI_ID \
  --count 1 \
  --instance-type $INSTANCE_TYPE \
  --key-name $KEY_NAME \
  --security-group-ids $SECURITY_GROUP_ID \
  --subnet-id $SUBNET_ID \
  --associate-public-ip-address \
  --region $REGION \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "✅ Instance launched: $INSTANCE_ID"

# -------- WAIT UNTIL RUNNING --------
echo "⏳ Waiting for instance to start..."
aws ec2 wait instance-running --instance-ids $INSTANCE_ID --region $REGION
echo "✅ Instance is running."

# -------- GET PUBLIC IP --------
PUBLIC_IP=$(aws ec2 describe-instances \
  --instance-ids $INSTANCE_ID \
  --region $REGION \
  --query 'Reservations[0].Instances[0].PublicIpAddress' \
  --output text)

echo "🌐 Public IP: $PUBLIC_IP"

# -------- WAIT FOR SSH --------
echo "⏳ Waiting for SSH service..."
sleep 60

# -------- SSH AND DEPLOY CALCULATOR --------
echo "🔧 Installing Apache and deploying calculator..."
ssh -o StrictHostKeyChecking=no -i "$KEY_FILE" ec2-user@$PUBLIC_IP << 'EOF'
  sudo yum update -y
  sudo yum install -y httpd
  sudo systemctl start httpd
  sudo systemctl enable httpd
  sudo tee /var/www/html/index.html > /dev/null <<'HTML'
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Calculator</title>
  <style>
    :root { --bg:#0f1115; --panel:#171a21; --btn:#222633; --accent:#4f7cff; --text:#e7e9ee; --muted:#9aa3b2; }
    *{box-sizing:border-box} body{margin:0;background:var(--bg);font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Helvetica,Arial,sans-serif;color:var(--text);display:flex;min-height:100vh;align-items:center;justify-content:center}
    .calc{width:min(360px,94vw);background:var(--panel);border-radius:20px;box-shadow:0 10px 30px rgba(0,0,0,.35);overflow:hidden}
    .display{padding:20px 16px 10px;text-align:right}
    .expr{min-height:22px;color:var(--muted);font-size:14px;word-wrap:break-word}
    .result{min-height:48px;font-size:32px;font-weight:600;word-wrap:break-word}
    .keys{display:grid;gap:8px;padding:12px;grid-template-columns:repeat(4,1fr)}
    button{appearance:none;border:0;border-radius:14px;padding:16px 12px;background:var(--btn);color:var(--text);font-size:18px;cursor:pointer;transition:transform .05s ease, filter .15s ease;user-select:none}
    button:active{transform:scale(.98)}
    .op{background:#2a2f3f}
    .accent{background:var(--accent);color:#fff}
    .span-2{grid-column:span 2}
  </style>
</head>
<body>
  <div class="calc" role="application" aria-label="Calculator">
    <div class="display" aria-live="polite">
      <div id="expr" class="expr"></div>
      <div id="result" class="result">0</div>
    </div>
    <div class="keys">
      <button data-key="AC" class="op">AC</button>
      <button data-key="DEL" class="op">DEL</button>
      <button data-key="%" class="op">%</button>
      <button data-key="/" class="op">÷</button>

      <button data-key="7">7</button>
      <button data-key="8">8</button>
      <button data-key="9">9</button>
      <button data-key="*" class="op">×</button>

      <button data-key="4">4</button>
      <button data-key="5">5</button>
      <button data-key="6">6</button>
      <button data-key="-" class="op">−</button>

      <button data-key="1">1</button>
      <button data-key="2">2</button>
      <button data-key="3">3</button>
      <button data-key="+" class="op">+</button>

      <button data-key="0" class="span-2">0</button>
      <button data-key=".">.</button>
      <button data-key="=" class="accent">=</button>
    </div>
  </div>

  <script>
    (function () {
      const exprEl = document.getElementById("expr");
      const resultEl = document.getElementById("result");
      let expr = "";
      let justEvaluated = false;

      function sanitize(s) {
        return s.replace(/[^\d+\-*/%.()]/g, "");
      }
      function toEvalString(s) {
        return s.replace(/%/g, "/100");
      }
      function setResult(v) {
        resultEl.textContent = v;
      }
      function update() {
        exprEl.textContent = expr || "";
      }
      function input(key) {
        if (key === "AC") {
          expr = "";
          setResult("0");
          justEvaluated = false;
          return update();
        }
        if (key === "DEL") {
          if (justEvaluated) { justEvaluated = false; }
          expr = expr.slice(0, -1);
          return update();
        }
        if (key === "=") {
          if (!expr) return;
          try {
            const value = Function("return (" + toEvalString(sanitize(expr)) + ")")();
            const out = Number.isFinite(value) ? (+value.toFixed(10)).toString().replace(/\.0+$|(\.\d*?)0+$/,"$1") : "Error";
            setResult(out);
            expr = out;
            justEvaluated = true;
          } catch {
            setResult("Error");
            justEvaluated = false;
          }
          return;
        }
        if (justEvaluated && /[0-9.]/.test(key)) {
          expr = "";
          justEvaluated = false;
        } else if (justEvaluated && /[+\-*/%]/.test(key)) {
          justEvaluated = false;
        }
        expr += key;
        update();
      }
      document.querySelectorAll("button[data-key]").forEach(btn => {
        btn.addEventListener("click", () => input(btn.getAttribute("data-key")));
      });
      const map = { "Enter": "=", "=": "=", "Backspace": "DEL", "Delete": "AC", "x": "*", "X": "*", "÷": "/", "×": "*" };
      window.addEventListener("keydown", (e) => {
        let k = e.key;
        if (map[k] !== undefined) k = map[k];
        if (/^[0-9.+\-*/()%]$/.test(k) || ["=", "Enter"].includes(k) || k === "Backspace" || k === "Delete") {
          e.preventDefault();
          input(k === "Enter" ? "=" : k);
        }
      });
    })();
  </script>
</body>
</html>
HTML
EOF

echo "✅ Calculator hosted at: http://$PUBLIC_IP"

```
