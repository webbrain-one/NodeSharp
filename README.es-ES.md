## Solución para la comunicación entre procesos de Node.js y C#

El principio detallado se puede ver en [NodeSharp](http://blog.qicheen.com/archives/14)
Principalmente se utiliza los móddures de child_process de Node.js y las entradas/salidas estándar en C#. En teoría, siempre que se encapsule la parte de C# en las entradas/salidas estándar, puede soportar cualquier lenguaje y sistema operativo.

### Uso

Se divide en dos partes: Node.js y C#
# Node.js


```markdown
'use strict';
const nodesharp = require('./nodesharp');


let start = () => {

	// var exeservice=new nodesharp('./exe/NodeSharpTest.exe');

	// var defaultOpt = {
	// 	exePath: 'NYSProcess.exe', 
	// 	autoReOpen: false, 
	// 	args: [], 
	// 	dataListener: (err, data) => {},
	// 	errorListener: (err, data) => {}
	// };

	let exeservice = nodesharp.connect({
		exePath: './exe/NodeSharpTest.exe',
		autoReOpen: true,
		args: []
	});
	return exeservice;
}

let onceCallBackTest = (exe) => {
	// El EXE ha iniciado un objeto de comunicación que debe estar formateado como una cadena JSON y debe tener un campo de comando
	let onceparam = {
		command: 'once',
		data: "demo-----------"
	};

	exe.send({
		param: onceparam,
		oncecb: (err, data) => {
			console.log(data);
		}
	});

}


let alwaysCallBackTest = (exe) => {

	let alwaysparam = {
		command: 'always',
		data: {
			demo: "long time data"
		}
	};

	exe.send({
		param: alwaysparam,
		alawyscb: (err, data) => {
			if (err)
				return console.error(err);
			console.log(data);
		}
	});
}


let stop = (exe) => {
	console.log('close exe')
	exe.close();
}

let exe = start();
alwaysCallBackTest(exe);
onceCallBackTest(exe);

// -----------------events-----------------

exe.on('close', (exitCode, realClose) => {
	console.log('close', exitCode, realClose)
})
exe.on('reopen', (exeInstance) => {
	console.log('reopen', exeInstance)
})
// exe.on('message', (message) => { // Raw Data
// 	console.log('message', message)
// })
// exe.on('data', (err, data) => { // formatted data
// 	console.log(data);
// })
exe.on('error', (error) => {
	console.log(error);
})
// -----------------end events-----------------


setTimeout(() => {
	stop(exe);
	exe.reOpen();
	setTimeout(() => {
		alwaysCallBackTest(exe);
	}, 1000)
}, 6000)

```
# CSharp
```markdown

Crear un proyecto, puede ser una aplicación de consola, también puede ser WinForms, o WPF, en resumen, solo necesita importar esta dll llamada NodeSharpLib
Después de iniciar el proyecto, llame a los métodos de NodeSharpLib para escuchar las llamadas de Node.js, generalmente colocado en el método Main del proyecto

static void Main(string[] args)
        {
            NodeSharp.Start((nodeparam)=> {
                RPCHandle rpc = nodeparam.GetRPCHandle();

                // Tarea única general
                if (nodeparam.command=="once")
                {
                    rpc.Send("once test"+nodeparam["data"]);
                }

                // Tarea de escucha prolongada
                if (nodeparam.command == "always")
                {
                    Task.Factory.StartNew(()=> {
                        while(true)
                        {
                            System.Threading.Thread.Sleep(3000);
                            try
                            {
                                dynamic param = nodeparam["data"];
                                var obj = new { date = DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss"), param = param.ToString(), demo = param["demo"] };
                                rpc.Send(obj);
                            }
                            catch (Exception e) {
                                rpc.SendWithError(e.ToString());
                            }
                        }
                    });
                }

            });
        }

```
### Imagen del efecto
![image](https://github.com/zyyc5/NodeSharp/blob/master/screen_shot.png)
