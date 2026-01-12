# Count-Characters-Words-and-Lines-in-a-Text-File-45-100

k = open('D:/a.txt', 'r')

char = 0
wc = 0
lc = 0

for line in k:
    lc += 1
    words = line.split()
    wc += len(words)
    char += len(line)

k.close()

print("The no. of characters is %d" % char)
print("The no. of words is %d" % wc)
print("The no. of lines is %d" % lc)

