		else if(t[0] == 6 && t[1] == 1){
			console.log("event key down");
			console.log("shift/alt/ctrl flag %d",t[6]);
			console.log("key code %d, char ch %s", t[5], String.fromCharCode(t[5]));

			if(t[4] != 0){
				var id = "";

				for(var j = 11; j<= t.length-1; j++){
					id += String.fromCharCode(t[j]);
				}

				console.log("target id %s",id);		
			}
			else{
				console.log("target Id is empty");
			}

			var duration = debsi4(t[7], t[8], t[9], t[10]);
			console.log("duration %d", duration);

			if(t.length > 11){
				var info = "";

				for(var j = 11; j<= t.length-1; j++){
					info += String.fromCharCode(t[j]);
				}

				console.log("other info %s",info);			
			}	

		}