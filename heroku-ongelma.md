Varmista, että sinulla on cs-tunnus, eli anna komento <code>cd /cs/home/tunnus</code>

Jos tulostus näyttää seuraavalta

<pre>
mluukkai@melkki:~$ ls /cs/home/eiolemassa
ls: cannot access '/cs/home/eiolemassa': No such file or directory
</pre>

Jos tunnusta ei ole, hanki se heti, ks [ohje](https://www.cs.helsinki.fi/tietotekniikka/k-ytt-luvat) 
Etene seuraavaan vaiheeseen kun saat tunnuksen (noin vuporokauden odottelun jälkeen).

Korjaus on seuraava:

1. mene kotihakemistoosi
2. siirrä .netrc cs-hakemistoon komennonna <code>mv .netrc /cs/home/tunnus/</code>
   (tunnus on käyttäjätunnuksesi)
3. tee symboolinen linkki komennolla <code>ln -s /cs/home/tunnus/.netrc</code>
4. varmista että kotihakemistossasi on .netrc ja että se on symlinkki
   eli anna komento  <code>ls -la .netrc</code>
   tuloksen pitäisi olla suunilleen seuraavanlainen
<pre>
   lrwx------ 1 mluukkai hyad-all 40 Jan 14  2014 .netrc -> /home/tktl-csfs/fs2/home/mluukkai/.netrc
</pre>
5. oikeudet kuntoon komennolla <code>chmod 600 /cs/home/tunnus/.netrc</code>