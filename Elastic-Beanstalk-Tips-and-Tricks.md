This page includes a list of tips and tricks for new Elastic Beanstalk users. They are not eb_deployer specific, but mostly has a straightforward implementation in eb_deployer.

* [Set autoscale group health check: a must do for load balanced environment](#set-autoscale-group-health-check-a-must-do-for-load-balanced-environment)
* How to setup https with eb_deployer
* "inactive_settings" for saving cost on blue green deployment
* How to avoid elasticbeanstalk setup default SSH security group rule for you
* How to setup papertrail integration on Elastic Beanstalk


Set autoscale group health check: a must do for load balanced environment
=====
http://www.onegeek.com.au/articles/lessons-learned-configuring-a-ha-multi-docker-container-elastic-beanstalk

How to setup https with eb_deployer
====
````yaml
common:
  option_settings:
    - namespace: aws:elb:loadbalancer
      option_name: LoadBalancerHTTPSPort
      value: "443"
    - namespace: aws:elasticbeanstalk:application
      option_name: Application Healthcheck URL
      value: "/"
    - namespace: aws:elb:loadbalancer
      option_name: SSLCertificateId
      value: "<%= @env.server_certificate %>"

````