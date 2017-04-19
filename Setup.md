First make sure:

>> sudo apt-get update

does not contain any errors. Remove the offending ppa's from /etc/apt/sources.list.d/

>> sudo apt-add-repository -y ppa:rael-gc/rvm
>> sudo apt-get update
>> sudo apt-get install rvm
>> source /etc/profile.d/rvm.sh 
>> rvm install ruby
>> rvm ruby-2.4.0
>> bundle exec middleman server