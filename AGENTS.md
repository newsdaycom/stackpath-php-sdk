# Repository instructions

## Newsday builds and deployments

For Newsday-owned projects, all application builds and deployments use the existing
`deploy_tool` API workflow shared with human Slack submissions. This is the sole
supported release path. Personal projects are outside this policy.

Select the registered project, source branch, build environment and deployment
target. Submit the documented API request, record its job ID, and monitor it through
completion. Slack notifications are automatic responsibilities of the service.
Release plans specify only these selections, documented API calls, job tracking
and acceptance checks. The service owns all downstream execution details.

Never implement an alternate build, publication, deployment or notification
workflow, patch notification metadata, or seek additional permissions to work
around a failed job. If a project is unavailable or a job fails, stop the release,
diagnose the service or its configuration through its normal methods, and report
any remaining central-tool blocker. Resolve the cause through the approved workflow.

Reversible local tests and code validation remain permitted. Infrastructure
authoring and normal pull requests remain permitted. Neither authorizes an
alternate application release path. Only explicit disaster recovery authorization
from the responsible human owner permits a documented, narrowly scoped exception.
Historical procedures and previous task approvals create no standing exception.
This requirement applies recursively and cannot be relaxed by child instructions
or generated templates. Follow the maintained API documentation at
https://github.com/newsdaycom/deploy_tool/blob/master/docs/api.md.
