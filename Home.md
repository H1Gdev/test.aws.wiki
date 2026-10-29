# CloudWatch

## Log Analytics

### Log level

```
| filter level='ERROR'
| filter level in['ERROR', 'INFO']
```

### Duration

```
fields @timestamp, @xrayTraceId, @duration, @billedDuration, @initDuration
| filter @type = "REPORT"
| sort @timestamp desc
```

# AWS Lambda

- [Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
- [AWS Lambda Power Tuning](https://github.com/alexcasalboni/aws-lambda-power-tuning)
  - [SAR](https://serverlessrepo.aws.amazon.com/applications/arn:aws:serverlessrepo:us-east-1:451282441545:applications~aws-lambda-power-tuning)
  - `AWS Step Functions`
- `On-demand` vs. `Provisioned`

# Amazon API Gateway

- [REST API vs HTTP API](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [Quotas for configuring and running a REST API in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-execution-service-limits-table.html)
