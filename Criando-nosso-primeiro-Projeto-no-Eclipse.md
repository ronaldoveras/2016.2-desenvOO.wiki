#Criando nosso primeiro Projeto no Eclipse 

Para criar nossa primeira classe Java no ambiente Eclipse, é preciso criar um Projeto Java. Um projeto Java no Eclipse corresponde a um Folder que contempla, normalmente, alguns arquivos específicos:

1) Um arquivo .classpath que contém as definições do que é necessário para seu projeto funcionar. Ex.:
   ` <?xml version="1.0" encoding="UTF-8"?>
        <classpath>
	    <classpathentry kind="src" path="src"/>
	    <classpathentry kind="con"  path="org.eclipse.jdt.launching.JRE_CONTAINER/
             org.eclipse.jdt.internal.debug.ui.launcher.StandardVMType/JavaSE-1.6"/>
	    <classpathentry kind="output" path="bin"/>
        </classpath>`
***

O arquivo acima nos indica que o projeto atual precisa da versão 1.6 do Java para funcionar, bem como, a existência de dois folders(diretórios) isolados: sendo o "src" para guardar códigos-fonte e o "bin" para armazenar os bytecodes (arquivos .class).

2) Um arquivo .project contendo as definições do projeto. É esse arquivo que faz com que uma pasta normal do seu sistema operacional como um projeto Eclipse. Abaixo segue um exemplo desse arquivo:
   ` <?xml version="1.0" encoding="UTF-8"?>`
        `<projectDescription>`
	    `<name>Aula01</name>`
	    `<comment></comment>`
	    `<projects>`
	    `</projects>`
	    `<buildSpec>`
		`<buildCommand>`
			`<name>org.eclipse.jdt.core.javabuilder</name>`
			`<arguments>`
			`</arguments>`
		`</buildCommand>`
	    `</buildSpec>`
	    `<natures>`
		`<nature>org.eclipse.jdt.core.javanature</nature>`
	    `</natures>`
        `</projectDescription>`

3) O folder "src", o qual guardará todo o código-fonte gerado pelo projeto em questão, bem como o folder "bin" que contém os bytecodes compilados dos códigos-fonte contidos na pasta src. Também teremos a pasta .settings, a qual armazena algumas preferências sobre um projeto, mas não entraremos em detalhes agora.

Bem, vamos iniciar a criação de um novo projeto. A partir do menu, vamos acessar a opção "File->New->Java Project". Basicamente, o que você precisa fazer é dar um nome a seu projeto, escolher a versão do ambiente Java que o projeto vai funcionar e escolher o layout do projeto, o que normalmente indico escolher a opção onde são criados folders separados para o código-fonte e os bytecodes. Em seguida, clicar no botão "Finish".