In both the test and production Jenkins environment, it is more efficient to have Jenkins automatically start up. The [start-up script](https://build.opensuse.org/package/view_file?file=jenkins.init&package=jenkins&project=devel%3Atools%3Abuilding&rev=c572da6430ad8dd0311ae553f60db26d) I like is from Pascal Bleser. Once you have saved the script into /etc/init.d, you may then configure the run-level. I just took the default.

<pre>
# chkconfig jenkins on
# chkconfig jenkins
jenkins on
</pre>

A great tutorial for installing Jenkins and getting started is this one [Jenkins: Continuous Integration (CI) or periodic build and regression test](http://www.yolinux.com/TUTORIALS/Jenkins.html).

I had a special need to install Jenkins on SUSE, so I used zypper.
<pre>
# sudo zypper addrepo http://pkg.jenkins-ci.org/opensuse/ jenkins
# zypper install jenkins
</pre>
See http://pkg.jenkins-ci.org/opensuse/.