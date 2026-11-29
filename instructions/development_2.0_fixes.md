# S.E.A.-L.I.O.N. — DEVELOPMENT 2.0 FIXES & DEPLOYMENT GUIDE
## Complete Step-by-Step Instructions for Maharghya (Frontend Owner)

---

## 📋 WHAT'S BEEN FIXED (Development 2.0)

| Component | Status | Details |
|-----------|--------|---------|
| **Backend Tests** | ✅ FIXED | Updated `tests/test_pipeline.py` — 15/15 tests passing. Matches current operator-trace analyzer (not old Otsu/auto-seg). |
| **Frontend Tests** | ✅ PASSING | 23/23 Bun tests passing. |
| **TypeScript** | ✅ PASSING | Zero errors (`tsc --noEmit`). |
| **Vite Build** | ✅ PASSING | Production build completes in 1.13s. |
| **Sample Images** | ✅ VERIFIED | All 4 JPG samples exist and load correctly. |
| **Code Quality** | ✅ READY | All gates pass — ready for AWS deployment. |

---

## ❌ WHAT'S PENDING (YOU MUST DO)

| # | Task | Owner | Status |
|---|------|-------|--------|
| 1 | Create AWS Account | Maharghya | ❌ NOT DONE |
| 2 | Create IAM User + Admin Access | Maharghya | ❌ NOT DONE |
| 3 | Create Access Keys (ID + Secret) | Maharghya | ❌ NOT DONE |
| 4 | Set Billing Alert ($1/month) | Maharghya | ❌ NOT DONE |
| 5 | Deploy Backend (SAM) | Maharghya | ❌ NOT DONE |
| 6 | Deploy Frontend (S3 + CloudFront) | Maharghya | ❌ NOT DONE |
| 7 | Verify End-to-End | Maharghya | ❌ NOT DONE |
| 8 | Submit by Nov 30, 11:59 PM IST | Team Leader | ❌ NOT DONE |

---

## 🎯 STEP-BY-STEP: FROM ZERO TO LIVE AWS DEPLOYMENT

### PHASE 0: PREREQUISITES (DO THIS FIRST)

#### 0.1 Install Required Tools
```bash
# Windows: Install AWS CLI v2
# Download from: https://aws.amazon.com/cli/
# Run installer, then verify:
aws --version
# Should show: aws-cli/2.x.x

# Install SAM CLI
# Option A: Chocolatey (recommended)
choco install aws-sam-cli

# Option B: pip
pip install aws-sam-cli

# Verify:
sam --version
# Should show: SAM CLI, version 1.x.x
```

#### 0.2 Install Bun (if not already)
```bash
# Windows:
powershell -c "irm bun.sh/install.ps1 | iex"
# Verify:
bun --version
# Should show: 1.4.x
```

---

### PHASE 1: CREATE AWS ACCOUNT & IAM USER

#### 1.1 Create AWS Account (if you don't have one)
1. Go to: **https://aws.amazon.com/free/**
2. Click **"Create a Free Account"**
3. Enter your email, password, account name
4. **Contact Information**: Select "Personal" or "Business" — use your real info
5. **Payment Method**: Add credit/debit card (required for verification, but Free Tier covers our usage)
6. **Identity Verification**: Phone call/SMS verification
7. **Support Plan**: Select **"Basic Support - Free"**
8. Wait for activation email (usually instant, sometimes up to 24 hours)

#### 1.2 Sign in to AWS Console
1. Go to: **https://console.aws.amazon.com/**
2. Sign in as **Root user** (email + password)
3. **Important**: Select region **ap-south-1 (Mumbai)** in top-right corner — **STAY IN THIS REGION FOR EVERYTHING**

#### 1.3 Create IAM User with Administrator Access
1. In AWS Console search bar, type **"IAM"** and click **IAM**
2. Left sidebar: **Users** → **Create user**
3. **User name**: `sealion-deployer`
4. **Provide user access to the AWS Management Console**: **UNCHECK** (we only need programmatic access)
5. Click **Next**
6. **Permissions options**: Select **"Attach policies directly"**
7. Search for: `AdministratorAccess` → Check the box
7. Click **Next** → **Create user**

#### 1.4 Create Access Keys for the IAM User
1. Click on the created user: **sealion-deployer**
2. Tab: **Security credentials**
3. Scroll to **Access keys** → **Create access key**
4. **Use case**: Select **"Command Line Interface (CLI)"**
5. Check: **"I understand the above recommendation..."**
6. Click **Next** → **Create access key**
7. **⚠️ CRITICAL: COPY BOTH VALUES NOW — YOU CANNOT SEE THE SECRET AGAIN**
   - **Access Key ID**: `AKIA...` (save this)
   - **Secret Access Key**: `abc123...` (save this)
8. Click **Done**

#### 1.5 Save Credentials Securely
Create a file `~/.aws/credentials` (or `C:\Users\<YourName>\.aws\credentials` on Windows):
```ini
[default]
aws_access_key_id = YOUR_ACCESS_KEY_ID_HERE
aws_secret_access_key = YOUR_SECRET_ACCESS_KEY_HERE
region = ap-south-1
output = json
```

---

### PHASE 2: SET UP BILLING ALERT (MANDATORY — DO NOT SKIP)

#### 2.1 Set Budget Alert ($1/month, 80% threshold)
Run this **single command** in your terminal (replace `YOUR_EMAIL`):
```bash
aws budgets create-budget --account-id $(aws sts get-caller-identity --query Account --output text) --budget '{
  "BudgetName": "SeaLion-Hackathon",
  "BudgetLimit": {"Amount": "1.00", "Unit": "USD"},
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST",
  "NotificationsWithSubscribers": [{
    "Notification": {"NotificationType": "ACTUAL", "ComparisonOperator": "GREATER_THAN", "Threshold": 80, "ThresholdType": "PERCENTAGE"},
    "Subscribers": [{"SubscriptionType": "EMAIL", "Address": "YOUR_EMAIL_HERE"}]
  }]
}'
```
**Verify**: Check your email for "AWS Budget Notification" — confirm subscription.

---

### PHASE 3: DEPLOY BACKEND (SAM)

#### 3.1 Navigate to Project
```bash
cd G:\SeaLion
```

#### 3.2 Build SAM Application
```bash
sam build
```
**Expected**: `Build Succeeded` message.

#### 3.3 Deploy (Guided — First Time Only)
```bash
sam deploy --guided
```
**Answer prompts exactly like this:**
```
Stack Name [sam-app]: sea-lion-hackathon
AWS Region [us-east-1]: ap-south-1
Parameter overrides: (press Enter for all defaults)
Confirm changes before deploy [y/N]: y
Allow SAM CLI IAM role creation [Y/n]: y
Save arguments to samconfig.toml [Y/n]: y
```
**Wait 3-5 minutes** for deployment to complete.

#### 3.4 Capture Stack Outputs (SAVE THESE — YOU NEED THEM FOR FRONTEND)
```bash
sam list stack-outputs --stack-name sea-lion-hackathon
```
**Copy and save these 5 values:**
| Output Key | Save As | Used For |
|------------|---------|----------|
| `ApiBaseUrl` | `API_BASE_URL` | Frontend `.env.production` |
| `HealthEndpoint` | `HEALTH_ENDPOINT` | Verify backend live |
| `FrontendBucketName` | `FRONTEND_BUCKET` | `aws s3 sync` target |
| `CloudFrontDistributionId` | `CF_DIST_ID` | Cache invalidation |
| `CloudFrontUrl` | `LIVE_APP_URL` | Live app + submission |

**Example format:**
```
ApiBaseUrl = https://abc123.execute-api.ap-south-1.amazonaws.com
HealthEndpoint = https://abc123.execute-api.ap-south-1.amazonaws.com/api/health
FrontendBucketName = sea-lion-hackathon-frontendbucket-xyz123
CloudFrontDistributionId = E1ABCDEFGHIJKL
CloudFrontUrl = https://d1abcdefghijkl.cloudfront.net
```

#### 3.5 Verify Backend is Live
```bash
curl <YOUR_HEALTH_ENDPOINT>
```
**Must return:**
```json
{
  "ok": true,
  "mode": "aws-live",
  "services": {
    "s3": "connected",
    "dynamodb_inspections": "connected",
    "dynamodb_telemetry": "connected"
  }
}
```
**If you see `"mode": "aws-live"` and all services `"connected"` → BACKEND IS LIVE ✅**

---

### PHASE 4: DEPLOY FRONTEND

#### 4.1 Create Production Environment File
```bash
cd G:\SeaLion
echo "VITE_API_BASE_URL=<YOUR_API_BASE_URL>" > .env.production
```
**Replace `<YOUR_API_BASE_URL>` with the `ApiBaseUrl` from step 3.4** (e.g., `https://abc123.execute-api.ap-south-1.amazonaws.com`)

#### 4.2 Build Production Bundle
```bash
bun run build
```
**Expected**: `dist/` folder created with `index.html`, `assets/` folder.

#### 4.3 Deploy to S3 (Frontend Bucket)
```bash
aws s3 sync dist/ s3://<YOUR_FRONTEND_BUCKET_NAME>/ --delete
```
**Replace `<YOUR_FRONTEND_BUCKET_NAME>` with `FrontendBucketName` from step 3.4**

#### 4.4 Invalidate CloudFront Cache
```bash
aws cloudfront create-invalidation --distribution-id <YOUR_CF_DIST_ID> --paths "/*"
```
**Replace `<YOUR_CF_DIST_ID>` with `CloudFrontDistributionId` from step 3.4**

**Wait 1-2 minutes** for invalidation to complete (status: `Completed`).

---

### PHASE 5: VERIFY END-TO-END (CRITICAL)

#### 5.1 Open Live Application
Open in browser: **`<YOUR_CLOUDFRONT_URL>`** (from step 3.4)

#### 5.2 Verify Health Badge (Top Header)
**Must show:**
- 🟢 **Green dot**
- Text: **"AWS live (ap-south-1)"**
- Latency: **e.g., "84ms"**

#### 5.3 Run Full Measurement Test
1. Click **Inspect** tab (if not already active)
2. Select **"Tallah Municipal Reservoir — Wall B"**
3. Click **"Run AWS Screening Measurement"**
4. Watch progress stages:
   - `01. Requesting a 5-minute S3 presigned upload URL...`
   - `02. Streaming the image directly to the private S3 bucket...`
   - `03. Lambda is measuring the aperture along the operator trace...`
   - `04. Annotated evidence stored in S3 and the record persisted to DynamoDB.`
5. **Verify result shows:**
   - Aperture (mm)
   - Water Loss (L/day)
   - Annual Loss (₹)
   - Risk Tier (LOW/MODERATE/CRITICAL)
   - Annotated image loads

#### 5.4 Verify History Tab
1. Click **History** tab
2. **Reload page** (F5)
3. Your measurement record **must appear** in the table
4. Click **View** → Modal opens with details
5. Click **Compare** → Switches to Compare tab

#### 5.5 Verify Compare Tab
1. In Compare tab, select **Baseline** and **Current** (same asset)
2. Click **"Run Change Comparison"**
3. Verify:
   - Delta metrics appear
   - Before/After slider works (drag handle)
   - Verdict banner shows

#### 5.6 Verify Telemetry Tab
1. Click **Telemetry** tab
2. Click **"Send Test Telemetry Packet"**
3. Gauges update with values
4. Source shows: **"aws-dynamodb"** or **"local-demo-simulated"**

**✅ IF ALL ABOVE WORK → DEPLOYMENT COMPLETE**

---

### PHASE 6: CLEAN DOCS & SUBMIT

#### 6.1 Update Documentation (Remove Unsupported Claims)
Edit these files to match **actual implementation**:
| File | Changes Needed |
|------|----------------|
| `README.md` | Remove "automatic crack detection" → say "operator-guided trace measurement" |
| `docs/IDEA_BRIEF.md` | Cite sources for 35-45% NRW stat; clarify reference photos are public-domain samples |
| `docs/BUILD_SUMMARY.md` | Verify all service justifications match deployed stack |
| `docs/DEMO_SCRIPT_3MIN.md` | Update to match actual live demo flow; remove fake precision numbers |
| `docs/MARKETING_AND_PITCH_PLAYBOOK.md` | Align with verified claims only |

**Key phrases to REMOVE:**
- ❌ "automatic crack detection"
- ❌ "₹0.00 guaranteed cost" → use "architected for low idle cost on AWS Free Tier"
- ❌ "certified structural judgment" → use "screening estimate requiring engineer review"
- ❌ "AWS IoT Core integration" → we use HTTP API → DynamoDB
- ❌ Reference photos as "Indian field evidence" → they're public-domain samples

#### 6.2 Record Demo Video (2 min 45 sec max)
**Structure:**
| Time | Content |
|------|---------|
| 0:00-0:30 | Bharat problem: water loss, bridge piers, diver shortage |
| 0:30-1:30 | Live measurement on deployed app (show real AWS pipeline) |
| 1:30-2:15 | History + Compare + Telemetry (show DynamoDB persistence) |
| 2:15-2:45 | Architecture + Free Tier compliance + Impact |

**Record with:** Phone screen capture, OBS, or any screen recorder.

#### 6.3 Create Google Drive Submission Folder
Create folder with **exactly these 5 files:**
```
SeaLion-Submission/
├── live_prototype_url.txt          # Your CloudFrontUrl (e.g., https://d1abc.cloudfront.net)
├── idea_brief.md                   # Problem, audience, approach, impact
├── build_summary.md                # AWS services used + why
├── code_repository_link.txt        # Your GitHub repo URL
└── demo_video.mp4                  # < 3 minutes
```

#### 6.4 Set Folder Permissions
- Right-click folder → **Share**
- **General access**: **"Anyone with the link"**
- **Role**: **Viewer**
- Copy link

#### 6.5 Submit (TEAM LEADER ONLY)
1. Go to Techfest submission portal
2. Paste **Google Drive folder link** in "Submission Link" field
3. **Deadline: November 30, 2026, 11:59 PM IST**
4. Only **Team Leader** can submit

---

## 🔑 CREDENTIALS CHECKLIST (SAVE THESE SECURELY)

| Credential | Value | Where Used |
|------------|-------|------------|
| AWS Access Key ID | `AKIA...` | `aws configure` |
| AWS Secret Access Key | `abc123...` | `aws configure` |
| Billing Alert Email | `your@email.com` | Budget notification |
| ApiBaseUrl | `https://xxx.execute-api.ap-south-1.amazonaws.com` | `.env.production` |
| HealthEndpoint | `https://xxx.execute-api.ap-south-1.amazonaws.com/api/health` | `curl` verification |
| FrontendBucketName | `sea-lion-hackathon-frontendbucket-xyz` | `aws s3 sync` |
| CloudFrontDistributionId | `E1ABCDEFGHIJKL` | `aws cloudfront create-invalidation` |
| CloudFrontUrl | `https://d1abcdefghijkl.cloudfront.net` | Live app + submission |

---

## 🚨 COMMON ERRORS & FIXES

| Error | Fix |
|-------|-----|
| `InvalidClientTokenId` | Wrong Access Key/Secret — re-run `aws configure` |
| `AccessDenied` | IAM user missing `AdministratorAccess` policy |
| `sam deploy` fails | Check region is `ap-south-1`; ensure `CAPABILITY_IAM` confirmed |
| Health endpoint returns `"mode": "local-demo"` | Backend not deployed — run `sam deploy` again |
| Frontend shows "API offline" | Wrong `VITE_API_BASE_URL` — check `.env.production` |
| Images don't load | CloudFront invalidation not complete — wait 2 min |
| `curl` times out | Wrong region — ensure all resources in `ap-south-1` |

---

## 📞 EMERGENCY CONTACTS

- **AWS Support**: Console → Support → Create case (Basic Support = free)
- **SAM Issues**: `sam logs --stack-name sea-lion-hackathon` to debug Lambda
- **CloudFront Issues**: Check invalidation status in CloudFront console

---

## ✅ FINAL VERIFICATION CHECKLIST (BEFORE SUBMISSION)

- [ ] AWS Account created, region `ap-south-1`
- [ ] IAM user `sealion-deployer` with `AdministratorAccess`
- [ ] Access Keys saved securely
- [ ] Billing alert set ($1/month, 80% email)
- [ ] `sam build` succeeds
- [ ] `sam deploy --guided` completes (stack: `sea-lion-hackathon`)
- [ ] 5 stack outputs captured
- [ ] `curl HealthEndpoint` → `"mode": "aws-live"`, all services `"connected"`
- [ ] `.env.production` created with correct `ApiBaseUrl`
- [ ] `bun run build` succeeds
- [ ] `aws s3 sync` completes
- [ ] CloudFront invalidation `Completed`
- [ ] Live app opens, health badge **GREEN "AWS live (ap-south-1)"**
- [ ] Measurement runs end-to-end (S3 → Lambda → DynamoDB)
- [ ] History tab shows record after reload
- [ ] Compare tab works (slider, delta metrics)
- [ ] Telemetry tab works
- [ ] Docs cleaned of unsupported claims
- [ ] Demo video recorded (< 3 min)
- [ ] Google Drive folder with 5 files, link sharing "Anyone with link"
- [ ] Team Leader submits Drive link by **Nov 30, 11:59 PM IST**

---

## 🎉 WHEN ALL CHECKBOXES TICKED → PROJECT COMPLETE

**You have successfully deployed S.E.A.-L.I.O.N. to AWS Free Tier and submitted for Techfest IIT Bombay Campus to Cloud Hackathon 2026-27.**

---

*Generated: 2026-11-29 | Development 2.0 Fixes | For Maharghya (Frontend Owner)*