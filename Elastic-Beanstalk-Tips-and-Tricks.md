This page includes a list of tips and tricks for new Elastic Beanstalk users. They are not eb_deployer specific, but mostly has a straightforward implementation in eb_deployer.

* [Set autoscale group health check: a must do for load balanced environment](#set-autoscale-group-health-check-a-must-do-for-load-balanced-environment)
* [How to setup https with eb_deployer](#how-to-ssl-certificates-with-eb_deployer)
* "inactive_settings" for saving cost on blue green deployment
* How to avoid elasticbeanstalk setup default SSH security group rule for you
* How to setup papertrail integration on Elastic Beanstalk


Set autoscale group health check get make self-healing work
=====
Autoscale group is awesome not only because it provides elastic scaling but also it is a self-healing mechanism. Bad instances can be detected, terminated and new instances can be provisioned to replace them. But this is not by default enabled for ElasticBeanstalk environments. To enable that you need setup both ELB health check and autoscale group health check.

To enable ELB health check, in option settings section:
````yaml
  - namespace: aws:elasticbeanstalk:application
    option_name: Application Healthcheck URL
    value: "/"    
````
To enable autoscale group health check, in your .ebextensions folder put in a config file:
````yaml
 Resources:
   AWSEBAutoScalingGroup:
     Type: "AWS::AutoScaling::AutoScalingGroup"
     Properties:
       HealthCheckType: "ELB"
       HealthCheckGracePeriod: "600"
````

The second step (autoscale group health check) is often get skipped, which will result in a weird situation: when ELB marks an instance bad and removes it from load balancing, autoscale group still thinks the instance is good so there is no new instance provisioned to replace it. You can end up with running out instances and whole service goes down.

Read more at: http://www.onegeek.com.au/articles/lessons-learned-configuring-a-ha-multi-docker-container-elastic-beanstalk

How to SSL certificates with eb_deployer
====
Today, anything you deployed with serious usage should be under https. It is very quick to configure SSL with eb_deployer given you have uploaded the certificates follow [AWS guide](http://docs.aws.amazon.com/IAM/latest/UserGuide/ManagingServerCerts.html#UploadSignedCert).

1. Use aws cli to figure out certificates ARNS:
    ````terminal
    % aws iam list-server-certificates
    {
        "ServerCertificateMetadataList": [
            {
                "ServerCertificateId": "XXXXXXXXXX",
                "ServerCertificateName": "my-production-ssl-certificate",
                "Expiration": "2015-12-18T23:59:59Z",
                "Path": "/",
                "Arn": "arn:aws:iam::xxxxxxxx:server-certificate/my-production-ssl-certificate",
                "UploadDate": "2015-06-18T18:37:03Z"
            },
            {
                "ServerCertificateId": "XXXXXXXXX",
                "ServerCertificateName": "my-staging-ssl-certificate",
                "Expiration": "2016-07-06T12:00:00Z",
                "Path": "/",
                "Arn": "arn:aws:iam::xxxxxxx:server-certificate/my-staging-ssl-certificate",
                "UploadDate": "2015-06-29T18:53:24Z"
            },
       }]
    }
    ````

1. Configure aws:elb:loadbalancer#SSLCertificateId option for each environment. Note the SSLCertificateId value should actually be certificate ARN in previous commands output
    ````yaml
    common:
      option_settings:
        - namespace: aws:elb:loadbalancer
          option_name: LoadBalancerHTTPSPort
          value: "443"
        - namespace: aws:elasticbeanstalk:application
          option_name: Application Healthcheck URL
          value: "/"
        
    environments:
      staging:
        option_settings:
          - namespace: aws:elb:loadbalancer
            option_name: SSLCertificateId
            value: "arn:aws:iam::xxxxxxx:server-certificate/my-staging-ssl-certificate"
     production:
        option_settings:
          - namespace: aws:elb:loadbalancer
            option_name: SSLCertificateId
            value: "arn:aws:iam::xxxxxxx:server-certificate/my-production-ssl-certificate"
    
    ````

1. Deploy and give it a try.
