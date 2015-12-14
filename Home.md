Exercise 7.2
# Use the file name mbox-short.txt as the file name
fname = raw_input("Enter file name: ")
fh = open(fname)
inp = fh.read()
count = 0
for line in fh:
    if line.startswith("X-DSPAM-Confidence:"):
        count = count + 1
        continue
jony = 0
for line in fh:
    if line.startswith("X-DSPAM-Confidence:"):
        line=line.rstrip()
        jony=jony + float(line[20:])
        continue
print "Average spam confidence:",float(jony/count)