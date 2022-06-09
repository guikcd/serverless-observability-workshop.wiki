Welcome to the serverless-observability-workshop wiki!

Ideas

* --(Cloud9 stack fail and rollback/destroy cloud9 instance: created 14:29, destroyed 15:32.)--
```
CloudFormation did not receive a response from your Custom Resource. Please check your logs for requestId [7df3bad3-c6c8-4b47-9333-31985ecf161d]. If you are using the Python cfn-response module, you may need to update your Lambda function code so that CloudFormation can attach the updated version.
```
* upgrade Lambda runtime to node14x (also fix this page https://serverless-observability.workshop.aws/en/030_cloudwatch/async_metrics_emf/modify_sam.html). Tested work without any code modifications (https://aws.amazon.com/blogs/developer/announcing-the-end-of-support-for-node-js-12-x-in-the-aws-sdk-for-javascript-v3/)
* Screenshots for https://serverless-observability.workshop.aws/en/030_cloudwatch/sync_metrics/validate_metrics.html are no more up2date
* Screenshots for https://serverless-observability.workshop.aws/en/030_cloudwatch/async_metrics_emf/validate_metrics.html are obsoletes
* Same for https://serverless-observability.workshop.aws/en/030_cloudwatch/alarms/create_alarm.html
* Same for https://serverless-observability.workshop.aws/en/030_cloudwatch/dashboards/create_dashboard.html
* cdk warnings:
```
$ cdk deploy -c stack_name=monitoring-app
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/aws-cloudwatch.CommonMetricOptions#dimensions is deprecated.
  Use 'dimensionsMap' instead.
  This API will be removed in the next major release.
[WARNING] @aws-cdk/core.ConstructNode#metadata is deprecated.
  use `metadataEntry`
  This API will be removed in the next major release.
[WARNING] @aws-cdk/core.ConstructNode#metadata is deprecated.
  use `metadataEntry`
  This API will be removed in the next major release.
[WARNING] @aws-cdk/core.ConstructNode#metadata is deprecated.
  use `metadataEntry`
  This API will be removed in the next major release.
[WARNING] @aws-cdk/core.ConstructNode#metadata is deprecated.
  use `metadataEntry`
  This API will be removed in the next major release.
[WARNING] @aws-cdk/core.ConstructNode#metadata is deprecated.
  use `metadataEntry`
  This API will be removed in the next major release.
[WARNING] @aws-cdk/core.ConstructNode#metadata is deprecated.
  use `metadataEntry`
  This API will be removed in the next major release.
```
* cdk upgrade to v2:
```
****************************************************
*** Newer version of CDK is available [2.24.0]   ***
*** Upgrade recommended (npm install -g aws-cdk) ***
****************************************************

NOTICES

19836   AWS CDK v1 entering maintenance mode soon

        Overview: AWS CDK v1 is entering maintenance mode on June 1, 2022.
                  Migrate to AWS CDK v2 to continue to get the latest features
                  and fixes!

        Affected versions: framework: 1.*, cli: 1.*

        More information at: https://github.com/aws/aws-cdk/issues/19836
```
* Operational dashboard on https://serverless-observability.workshop.aws/en/030_cloudwatch/dashboards/create_dashboard.html is empty just the first metric is OK
* https://serverless-observability.workshop.aws/en/050_logging/logging-consumers/querying_logs.html use 24 August 2022 -> 2023. Or use
```
aws logs start-query --log-group-name /aws/lambda/$getAllItemsFunction --start-time $(date --date="2 year ago" "+%s") --end-time $(date "+%s") --query-string 'fields @message | limit 10'
```
* Increase Cloud9 disk size? free space 1Go
* All jq | sed to be replace with jq --raw-output
* https://serverless-observability.workshop.aws/en/090_insights/lambda_insights.html Distributed tracing broken link
* https://serverless-observability.workshop.aws/en/120_cleanup/workspace.html: Remove CloudFormation Serverless-Observability-Wksp-C9 stack instead the Cloud0 directly and also ELIMINAR SYNTHETIC CANARY API title to be rewritten