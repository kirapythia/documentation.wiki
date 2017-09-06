> _A **primer** is a first textbook for teaching of reading, such as an alphabet book or basal reader. The word also is used more broadly to refer to any book that presents the most basic elements of any subject._
>
> _source: [Wikipedia: Primer (textbook)](https://en.wikipedia.org/wiki/Primer_(textbook))_

# Technology Primers

This page describes various technical topics from the point of view of a beginner. Each of the topics is meant to be roughly the length of one printed paper sheet - although printing these is not recommended - and cover just the bare necessities of the topic matter while providing lots of further reading in form of links and other references.

---

## AWS CloudFormation

> [Product Page](https://aws.amazon.com/cloudformation/), [User Guide](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)

AWS CloudFormation _(CF for short)_ is AWS' programmable solution for implementing the [Infrastructure as Code](https://en.wikipedia.org/wiki/Infrastructure_as_Code) principle on top of AWS services.

The most general explanation is that CF allows developer to define template files which describe the needed resources such as EC2 virtual machines, S3 buckets, RDS databases, VPCs, Security Groups and so on and on. The template is then activated by creating a CF _Stack_ which reads in the template and any possible user defined parameters and proceeds to launch all resources defined in the template to produce the desired cloud infrastructure.

As development progresses, the stack can also be updated by further refining the template contents. The stack is updated by creating a _Change Set_ and using the updated template as base; CF is smart enough to figure out what needs to be changed and thus updates only the needed parts of the whole infrastructure with minimal updates.

To summarize, workflow with CF is straightforward:

 1. Define needed resources in CF template
 1. Launch or update existing stack using the template

When developing CloudFormation templates, the following links are invaluable entry points to the rest of CF's reference documentation.

### Further reading and resources

 - [AWS Resource Types Reference](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html) lists all available resources and their properties.
 - [AWS Intrinsic Function Reference](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html) lists all CF functions which are used to extract attributes from created resources, link resources together etc.
 - [AWS CloudFormation Templates](https://aws.amazon.com/cloudformation/aws-cloudformation-templates/) contains various example CF templates and other useful example materials