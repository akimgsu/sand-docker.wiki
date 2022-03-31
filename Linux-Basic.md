## File Structure

/bin, /usr/bin, /usr/local/bin: basic linux command
/sbin, /usr/sbin: system linux command
/libXX, /usr/libXX/*.so
/usr: applications & utilities
/etc/passwd, /etc/hostname, /etc/httpd/conf.d/httpd.conf : system configulations - ASCII test
/var : applications data ex) logs email...
/tmp, /run :  temporary files
/proc: snap shot for memory ex) ls /proc
/sys: hardware information
/root, /home/[user]: home directory
/dev: devices file

## Commands
- man: ls /usr/share/man
   man ls: space-> next page, enter-> next line, b-> backward, q-> quit
   man -k(list) passwd; man 5 passwd
- ls -a(all), -l(list), -R(sub-directory), -d(directory itself)
- mkdir -m(permission), -P(create parent directories), rmdir(-p), cd
ex) mkdir -m 777 test.dir
- cp -i(overwrite), -r(directory copy)
ex) cp /etc/passwd /etc/hosts conf.d/; cp conf.d conf.d.backup
- mv
- rm -r(directory) -f(force)

## Editors
- vi, vim, emacs, nano
- Command(esc), Input(a,i,o, A,I,O), Ex(:, /, ?) modes
-- :e! (cancel edit), :w, :w newfile(New name), :q!,  :wq, :r filename(insert the file)
-- /words (find), :%s/log/LOG/g (find & change all)
-- Environment : set number/nomumber, set ts=2(tab), set paste
-- vi ~/.vimrc(vi editor configration) 
- echo "content" > file.txt
- cat > file2.txt [input text] <control+d>(quit)



