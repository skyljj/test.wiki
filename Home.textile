Welcome to the test wiki!

# 1) login -> 取得 token
curl -k -s -X POST "https://<MGMT>/api/login" \
  -H "Content-Type: application/json" \
  -d '{"username":"<USER>","password":"<PASS>"}' \
  -c /tmp/pf_cookies.txt -D /tmp/pf_headers.txt -o /tmp/pf_login.json

# 有些版本回 token 在 json 裡面，例如 {"token":"..."} 或 cookie-based session。
# 假設 server 回 {"token":"ABC..."}，下面示範用 jq 取 token：
TOKEN=$(jq -r '.token // .session' /tmp/pf_login.json)

# 2) 取得合規報告 (endpoint 依實際文件調整)
curl -k -s -X GET "https://<MGMT>/api/compliancereport" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Accept: application/json" \
  -o /tmp/pf_compliance.json

# 3) 用 jq 過濾非合規項目（依 JSON structure 調整 path）
jq '.resources[] | select(.compliant == false)' /tmp/pf_compliance.json
