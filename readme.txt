
$ -> Guest prompt
# -> Root prompt

/ -> Absolute parent location
~ -> Home location

. -> Current location
.. -> Parent location

Directory Commands 
Create Directory -> mkdir or md
Change Directory -> cd
Remove Directory -> rmdir or rm 
List Directory -> ls or dir
Print Working Directory -> pwd

TODO: Write down Directory commands flags
-p -> Parent directory bhi create karega.
-l -> Long listing (permission, owner, size, date show karta hai)
-t -> Time ke hisaab se sort karega (latest first)
-a -> Hidden files show karega (.git, .env)
-e -> Linux me standard ls flag nahi hai (system dependent hota hai)

File Commands
Create File -> touch, nano , vi, vim
Remove File -> rm
Copy File -> cp
Move File -> mv
Rename File -> mv or ren
View File -> cat, less, more, tail, head

TODO: Write down File commands flags
-p -> Original permission preserve karega
-l -> File details long format me show karega
-t -> Custom timestamp set karega
-a -> Hidden files show karega
-e -> Escape characters interpret karega


File Permissions Indicators

- ->file
d -> directory

owner r w x 

group r w x 

others r w x 

read -> 4
write -> 2
execute -> 1
TODO: explore chmod and chown
Symbolic Method
chmod u+x file.txt
u = user
g = group
o = others
a = all

Numeric Method:
chmod 644 file.txt

chown : change owner
chown username file.txt

Owner + Group:
chown username:group file.txt



TODO: Write grep flags
Flag
-i ->Case insensitive
-n->Line number show
-r->Recursive search
-v->Inverse match
-w->Exact word match
-c->Count matches
-l->Show file name only
