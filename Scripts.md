 **cloneRepo.sh**    
  
#!/bin/bash  

if [[ $# -eq 0 ]] ; then  
    echo 'Provide catalogue name after script name. Your repo will be cloned to ~/<catalogueName>'  
    exit 0  
fi  
  
set -e  
echo so it begins....  
DIR=$1  
cd ~  
mkdir $DIR  
echo Dir parameter  
git clone https://github.com/patiem/ships_JA $DIR  
echo repo cloned  

cd $DIR  

show estimates + reports  
scripts/reports.sh  

**launchGame.sh**

#!/bin/bash

This script launches the server and both of the clients  
The script automatically adjusts to the downloaded jar file version  

set -e  
cd ..  
mvn clean install -q  
echo "Server has been intalled, server launch in progress"  
cd scripts  
sh launchServer.sh  
echo "Server started, launching the 1st client"  
sh launchClient.sh  
echo "Launching the 2nd client"  
sh launchClient.sh  
echo "Second client launched"  
  
**launchClient.sh**  
      
#!/usr/bin/env bash  
  
  
This script launches the client    

cd ..  
java -jar ./client/target/client*.jar &  
  
  
**launchServer.sh**  
  
  
#!/usr/bin/env bash

This script launches the server

cd ..
java -jar ./server/target/server*.jar &  


**reports.sh**  
  
 
#!/bin/bash  
  
  
  
echo "Numbers for Boss"  

echo 'Number of tests:'
mvn test | grep elapsed | grep -oP 'run: \K[0-9]*' | paste -s -d+ - | bc

echo 'Commits on master:'
git rev-list HEAD --count

echo 'Number of interfaces:'
grep -roh 'public interface' --include=\*.java | wc -l

echo 'Number of java code lines:'
( find ./ -name '*.java' -print0 | xargs -0 cat ) | wc -l

echo 'Number of public APIs:'
grep -r 'public \|default ' --include=\*.java | grep -v "class\|enum\|interface\|test\|new" | grep '(.*).*{$' | wc -l

echo 'Number of private APIs:'
grep -r 'private ' --include=\*.java | grep -v "class\|enum\|interface\|test\|new" | grep '(.*).*{$' | wc -l

echo 'Number of package private APIs:'
grep -r '(.*).*{$' --include=\*.java | grep -v "class\|enum\|interface\|test\|new\|public\|private\|if\|else\|for\|while\|catch\|default\|switch" | wc -l

echo 'Number of packages:'
find -path '*/java/*' -type d | wc -l

echo 'Generating reports:'
mvn clean install site site:stage
firefox $PWD/target/site/modules.html