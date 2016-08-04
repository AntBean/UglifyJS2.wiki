		else if(t[0] == 7 && t[1] == 1){
			console.log("event mouse focus or blur");

			if(t[4] != 0){
				var id = "";

				for(var j = 10; j<= t.length-1; j++){
					id += String.fromCharCode(t[j]);
				}

				console.log("target id %s",id);			
			}
			else{
				console.log("target id is empty");
			}

			if(t[5]){
				console.log("mouse focus");
			}
			else{
				console.log("mouse blur");
			}

			var duration = debsi4(t[6], t[7], t[8], t[9]);
			console.log("duration %d", duration);			
		}