#User guide
***
It works like FWaaS. It adds traffic optimization rules supported by SoloWAN software.

##Dashboard:
1. Create traffic rules. Possible rules are:
       1. Firewall rules (allow, deny, reject)
       2. Optimization rules (optimize)

![](https://github.com/carlosv5/OaaS-network/blob/master/img_wiki/guia1.png)
2. Create policy with required rules:

![](https://github.com/carlosv5/OaaS-network/blob/master/img_wiki/guia2.png)
3. Create an optimizer with required policy:

![](https://github.com/carlosv5/OaaS-network/blob/master/img_wiki/guia3.png)
4. Update optimizer to change the state of optimizer process and its configuration parameters

![](https://github.com/carlosv5/OaaS-network/blob/master/img_wiki/guia4.png)
           5. Optimizer in active state

![](https://github.com/carlosv5/OaaS-network/blob/master/img_wiki/guia5.png)
***
##Command Line:
These are the CLI commands of OaaS:

* `   optimizer-create`                  Create an optimizer.

* `   optimizer-delete`                  Delete a given optimizer.

* `   optimizer-list`                    List optimizers that belong to a given tenant.

* `   optimizer-policy-create`           Create an optimizer policy.

* `   optimizer-policy-delete`           Delete a given optimizer policy.

* `   optimizer-policy-insert-rule`      Insert a rule into a given optimizer policy.

* `   optimizer-policy-list`             List optimizer policies that belong to a given tenant.

* `   optimizer-policy-remove-rule`      Remove a rule from a given optimizer policy.

* `   optimizer-policy-show`             Show information of a given optimizer policy.

* `   optimizer-policy-update`           Update a given optimizer policy.

* `   optimizer-rule-create`             Create an optimizer rule.

* `   optimizer-rule-delete`             Delete a given optimizer rule.

* `   optimizer-rule-list`               List optimizer rules that belong to a given tenant.

* `   optimizer-rule-show`               Show information of a given optimizer rule.

* `   optimizer-rule-update`             Update a given optimizer rule.

* `   optimizer-show`                    Show information of a given optimizer.

* `   >optimizer-update`                 Update a given optimizer.
