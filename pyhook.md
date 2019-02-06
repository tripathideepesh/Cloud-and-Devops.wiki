`#!/usr/bin/python
import sys
import subprocess
import json
import re
old, new, branch = sys.stdin.read().split()
print old
print new
print branch
commitslog = subprocess.Popen(["git", "log", "--oneline","%s..%s" %(old, new)], stdout=subprocess.PIPE)
commitreferences = commitslog.stdout.readlines()
commitcount = len(commitreferences)
#commitMessages=str(commitslog.stdout.readlines()[1])
pattern = "^T\d*:.*:.*"

proc5 = subprocess.Popen(["git", "config","--get","user.name"], stdout=subprocess.PIPE)
userIDresp=str(proc5.stdout.read())
print "XXXX USER " + userIDresp + "XXX"


for index in range(0,commitcount):
  spaceindex= commitreferences[index].find(' ')-1
  revid = commitreferences[index][:spaceindex]
  comments = commitreferences[index][spaceindex+2:]
  print comments
  if re.search(pattern,comments) or comments.find('Merge remote-tracking branch')>0 or comments.find('Merge branch')>0:
    if (comments.find('Merge remote-tracking branch')>0 or comments.find('Merge branch ')>0) and index == 0:
      print "The commit relates to merging so ignoring" + revid 
#      sys.exit(0)
    else:
      print "######  Pattern OK ####" + revid 
  else:
    print "##############################################################"
    print "PATTERN MISMATCH IN ONE OF YOUR COMMIT MESSAGE "
    print "Expected <<TASKID>>:<<ACTION>>:<<COMMENTS>> "  
    print "<<TASKID>>:Phabricator Task ID "  
    print "<<ACTION>>: Kept for Future use Keep 'NA' right now "  
    print "<<COMMENTS>>:Short Note on the commit"  
    print "Example  T3194:NA:Updates Release 2 "
    print "You ENTERED:" + comments
    print "##############################################################"  
  

#  userproc =  subprocess.Popen(["git", "show",revid], stdout=subprocess.PIPE)

print "Total Commits"
print commitcount
if commitcount ==0:
  sys.exit(0)
proc = subprocess.Popen(["git", "rev-list", "--oneline","--first-parent" , "%s..%s" %(old, new)], stdout=subprocess.PIPE)
commitMessage=str(proc.stdout.readlines()[0])
proc1 = subprocess.Popen(["git", "show", new], stdout=subprocess.PIPE)
#revisioninfo=str(proc1.stdout.readlines())
if commitMessage.find('Merge remote-tracking branch')>0:
  user=str(proc1.stdout.readlines()[2])
else:
  user=str(proc1.stdout.readlines()[1])

#if revisioninfo.find('Merge:'):
#  user=str(proc1.stdout.readlines()[1])
#else:
#  user=str(proc1.stdout.readlines()[2])

commitMsgSpaceIndex = commitMessage.find(' ')
print "Full Message" +  commitMessage
#Merge remote-tracking branch 

commitRef = commitMessage[:commitMsgSpaceIndex]
commitMessage = commitMessage[commitMsgSpaceIndex+1:]

taskid = commitMessage[:commitMessage.find(':')]
requestedAction = commitMessage[commitMessage.find(':')+1:commitMessage.rfind(':')]
#requestedAction = requestedAction[:len(requestedAction)]
print requestedAction
pattern2 = "\"id\":"+ taskid[1:] +",*"
	
#print commitMessage
spaceindex= user.find('<')-1
phabid= user[8:spaceindex]
#print "xx"+user[8:spaceindex]+"xx"
proc3 = subprocess.Popen(["curl", "http://10.64.111.61:8080/api/user.search","-d","api.token=api-sxdwgbxjh46zxzr7zvazbrpgjjck","-d","queryKey[0]=all","-d","constraints[usernames][0]="+phabid], stdout=subprocess.PIPE)
response=str(proc3.stdout.readlines())
#print response
proc4 = subprocess.Popen(["curl", "http://10.64.111.61:8080/api/maniphest.search","-d","api.token=api-sxdwgbxjh46zxzr7zvazbrpgjjck","-d","constraints[assigned][0]="+phabid,"-d","constraints[statuses][0]=open"], stdout=subprocess.PIPE)
response1=str(proc4.stdout.readlines())
response2=response1[2:-2]
#response3=response1[:-2]
#print response2
responsedata = json.loads(response2)
#print pattern2
#print "##### Total Tasks Open " + str(len(responsedata['result']['data'])) + " ########" + "#FOR USER " + phabid
#print responsedata['result']['data'][0]['id']
usersindex=response.find('"'+phabid+'",')
print "xx"+commitMessage+"xx" + str(commitMessage.find('Merge branch'))
if commitMessage.find('remote-tracking branch')!=-1 or commitMessage.find('Merge branch')!=-1:
  print "## Merge Commits are Ignored by the Hook###"
  sys.exit(0)
else:
  if usersindex!=-1:
    if re.search(pattern,commitMessage):
      if re.search(pattern2,response2):
        print "Task ID Check OK " + taskid
        print "Pattern Check OK " + taskid
        print "#######################################################################"  
        print "Thank you " + phabid + "!! Please watch this place for future"
        proc4 = subprocess.Popen(["curl", "http://10.64.111.61:8080/api/maniphest.edit","-d","api.token=api-sxdwgbxjh46zxzr7zvazbrpgjjck","-d","transactions[0][type]=comment","-d","transactions[0][value]='New Commit From "+  phabid +"'","-d","objectIdentifier="+taskid], stdout=subprocess.PIPE)
        response4=str(proc4.stdout.readlines())
        if requestedAction=="resolved" or requestedAction=="Resolved" or requestedAction=="Closed" or requestedAction=="closed":
          proc5 = subprocess.Popen(["curl", "http://10.64.111.61:8080/api/maniphest.edit","-d","api.token=api-sxdwgbxjh46zxzr7zvazbrpgjjck","-d","transactions[0][type]=status","-d","transactions[0][value]=resolved","-d","objectIdentifier="+taskid], stdout=subprocess.PIPE)
          response5=str(proc4.stdout.readlines())
          proc6 = subprocess.Popen(["curl", "http://10.64.216.90:8080/job/Phabricator_Integration_SB/buildWithParameters","-d","api.token=jenkinsphabintegrationsb","-d","TARGETPHID="+taskid,"-d","BUILDID=123"], stdout=subprocess.PIPE)
          response6=str(proc4.stdout.readlines())
        print "##############################################################"  
        print "###########The Commit Ref Is #"+ commitRef +"###########################"  
        print "####################"+ commitMessage +"#####################################"  
        print "##############################################################"  
        sys.exit(0)
      else:
        print "###########WHY IS THIS REJECTED###########"  
        print "##############################################################"  
        print "Task ID "+taskid+ " is not one of the open task assigned to you"
        print "##### You have " + str(len(responsedata['result']['data'])) + " Open Tasks ########"
        for index in range(0,len(responsedata['result']['data'])):
             print "T" +  str(responsedata['result']['data'][index]['id']) + ":" + str(responsedata['result']['data'][index]["fields"]["name"]) 
        print "##############################################################"  
        sys.exit(1)
    else:
      print "###########WHY IS THIS REJECTED###########"  
      print "##############################################################"  
      print "PATTERN MISMATCH IN ONE OF YOUR COMMIT MESSAGE "
      print "KINDLY Folllow <<TASKID>>:<<ACTION>>:<<COMMENTS>> "  
      print "<<TASKID>>:Phabricator Task ID "  
      print "<<ACTION>>:Kept for Future, enter 'NA' for now "  
      print "<<COMMENTS>>:Short note on the commit"  
      print "Example  T3194:NA:Updates Release 2 "
      print "You ENTERED:" + commitMessage
      print "##############################################################"  
      sys.exit(1)
    #print response1
  else:
    print "###########WHY IS THIS REJECTED###########"  
    print "##################################################################"  
    print "Hello  " + phabid + ","
    print "You need you to provide your correct phabricator ID/Git ID in the Author Name field during commit"
    print "####################HOW TO SET THIS AUTHOR NAME ?########"
    print "If you are using Eclipse, please check eclipse.. windows..prefernces..team..git tab for updating the same"
    print "Or else get in touch with GIT Admin of your project"
    print "#################################################################"  
    sys.exit(1)
`