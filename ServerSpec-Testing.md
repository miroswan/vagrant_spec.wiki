The goal of this section is to create some basic ServerSpec tests so we can automate the functionality of the system. By the end of this section, you should be able to:

* Write a ServerSpec Test
* Configure the Vagrantfile for SeverSpec Testing

## Writing ServerSpec

First, create a directory called serverspec. This is the default testing directory for serverspec files. Next, create a file in this directory called mesos_spec.rb with the following contents:

```
describe 'mesos_masters' do
  it 'port 5050 is open' do
    expect(port(5050)).to be_listening
  end

  it 'service mesos-master is running' do
    expect(service('mesos-master')).to be_running
  end
end
```

Let's break this down. 

The [describe](http://rspec.info/documentation/3.5/rspec-core/RSpec/Core/ExampleGroup.html#describe-class_method) method takes a parameter that describes what we are testing within its block. In this case, we are testing the mesos_masters that we've deployed via Ansible. 

Each it method takes a string parameter that describes what we are actually testing. In RSpec we use expectations and matchers to validate the functionality of anything within our code. In the context of serverspec, we are using ServerSpec matchers to validate that Server resources are in the desired state. The first test expects that port 5050 is listening on each node. port is a serverspec method that takes an integer as the port number. be_running is the matcher to use to validate if the port is running. In the second test, we validate that the service master-master is running. We use the ServerSpec method service to pass in the mesos-master service name and use the be_running matcher to validate that the service is indeed running. A full list of ServerSpec resources and their corresponding matchers can be found [here](http://serverspec.org/resource_types.html). 

Tip: ServerSpec supports a command method that allows you to validate the standard output, standard error, and exit code of a command. You can leverage this method and matcher set to test just about anything you would need on each system in your fleet. 

Note: You will notice that the ServerSpec documentation uses the should syntax instead of the expect syntax. In the world of RSpec testing, should syntax is considered deprecated in favor of expect. Take a look at [Better Specs](http://betterspecs.org/) to get a handle on RSpec best practices for a clean code base. 

 