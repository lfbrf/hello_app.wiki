# Chapter 1
## Parte 1
1)Which website hosts the Ruby gem for Ruby on Rails? Hint: When in doubt, Google it.  
` `https://rubygems.org/ 
2)What is the current version number of Rails? <br/>
 ` ` 5.1.3 <br/>
3)As of this moment, how many total times has Ruby on Rails been downloaded? <br/>
  ` `15,418,854,656<br/>
<br/>
## Parte 2
1)According to the default Rails page, what is the version of Ruby on your system? Confirm by running ruby -v at the command line. <br/>
  ` `ruby 2.4.1p111 (2017-03-22 revision 58053) [x86_64-linux] <br/>
2)What is the version of Rails? Confirm that it matches the version installed in Listing 1.1. 5.1.2 <br/>
 ` ` Estou usando a mesma do tutorial para evitar possiveis conflitos por default vem na 5.1.3<br/>

## Parte 3
1)Change the content of the hello action in Listing 1.8 to read “hola, mundo!” instead of “hello, world!”. <br/>
 ` ` Fiz oque foi pedido e exibe a mensagem "hola, mundo!" <br/>
2)Show that Rails supports non-ASCII characters by including an inverted exclamation point, as in “¡Hola, mundo!” (Figure 1.13).17 To get a ¡ character on a Mac, you can use Option-1; otherwise, you can always copy-and-paste the character into your editor. <br/>
  ` `Suporta pois fiz o teste aqui e exibiu a mensagem corretamente no browser sem erro de escrita <br/>
3)By following the example of the hello action in Listing 1.8, add a second action called goodbye that renders the text “goodbye, world!”. Edit the routes file from Listing 1.10 so that the root route goes to goodbye instead of to hello (Figure 1.14). <br/>
  ` `Segui oque foi proposto, troquei a rota e acao e a amensagem “goodbye, world!” foi exibida corretamente.<br/>
## Parte 4
1)By making the same change as in Section 1.3.4.1, arrange for your production app to display “hola, mundo!”.<br/>
 ` `Mudei oque e pedido e exibe normalmente
2)As in Section 1.3.4.1, arrange for the root route to display the result of the goodbye action. When deploying, confirm that you can omit master in the Git push, as in git push heroku.<br/>
 ` `Pode omitir o master, testei e funcionou.
## Parte 5
1)Run heroku help to see a list of Heroku commands. What is the command to display logs for an app?
Use the command identified in the previous exercise to inspect the activity on your application. <br/>
` ` O comando e `heroku logs`
2)What was the most recent event? (This command is often useful when debugging production apps.)<br/>
` `  2017-08-15T00:54:12.530869+00:00 heroku[web.1]:Process exited with status 0

