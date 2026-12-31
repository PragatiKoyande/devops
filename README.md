D:\pragati\HELM_LATEST_26082026>k patch deployment loki -n logging --type=merge -p "{\"spec\":{\"strategy\":{\"type\":\"Recreate\"}}}"
The Deployment "loki" is invalid: spec.strategy.rollingUpdate: Forbidden: may not be specified when strategy `type` is 'Recreate'
