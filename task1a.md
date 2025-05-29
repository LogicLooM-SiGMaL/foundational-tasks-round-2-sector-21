# Please write your answers for Task 1A here ...
adiyogi
/home/adiyogi/LogicLoom
mkdir task1 && cd task1
bin/xlsx2csv -s 1 -n "Scores-1" task1/neetdataanalysis.xlsx | csvcut -C srl > cleaned.csv
