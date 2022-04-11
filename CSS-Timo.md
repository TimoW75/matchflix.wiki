Made changes to the css and added PE to my page. See code blow.
## Before:
````css
.seriesGrid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    text-align: center;
    margin-top: 25px;
 

    section {
        height: 250px;
        width: 180px;
        border-radius: 30px;
        margin: 10px auto 10px auto;
    }

    // button{
    input {
        color: transparent;
        height: 250px;
        width: 182px;
        appearance: none;
        border-radius: 30px;
        position: relative;
    }

    label {
        color: $text-color;
        position: relative;
        top: -50%;
        font-size: 1.3em;
        font-weight: bold;
        font-family: Georgia, 'Times New Roman', Times, serif;
    }
}



.seriesGrid input:checked {
    opacity: 0.8;
    border-radius: 30px;
    background-color: $bg-color;
    border: 4px solid green;
    margin: 0;

}


.seriesGrid {
    .button {
        height: 250px;
        width: 250px;
        border-radius: 150px !important;
        background-color: $btn-color;
        position: fixed;
        top: 78%;
        left: 22%;

        p {
            margin-top: 10px;
            font-size: 1.5em;
            font-weight: bold;
            font-family: Georgia, 'Times New Roman', Times, serif;
            color: $text-color;
            margin-top: 10px;
            top: 0;
        }

        #submit {
            margin-top: 25px;
            height: 50px;
            text-align: center;
            border: none;
            background-color: transparent;
            font-size: 1.5em;
            font-weight: bold;
            font-family: Georgia, 'Times New Roman', Times, serif;
            color: $text-color_white;       
        }

        input {
            height: 50px;
            text-align: center;
            border: none;
            background-color: transparent;
            font-size: 1.5em;
            font-weight: bold;
            font-family: Georgia, 'Times New Roman', Times, serif;
            color: $text-color;
            margin-left: 70px;

        }
    }
}

.seriesGrid img{
    position: absolute;
    width: 180px;
    height: 250px;
    border-radius: 30px;
}

#seriesPage{
    margin-bottom: 175px;

}
````

## After:
I have changed the variable names to match the teams chosen names. Shortend the css and combined the 2 series-grid sections of the previous code. Furthermore i have changed the px sizes to em since this was the teams chosen property.

````css

.series-grid input:checked {
    opacity: 0.8;
    border-radius: 2em;
    background-color: $bg-color;
    border: .5em solid green;
    margin: 0;
}


.series-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    text-align: center;
    margin-top: 2em;

    .button {
        height: 15em;
        width: 15em;
        border-radius: 8em;
        background-color: $btn-main-bg;
        position: fixed; 
        justify-self: center;
        bottom: -5em;
       
        #submit {
            margin-top: 1em;
            border: none;
            font-size: 1.5em;
            color: $text-color_white;       
        }
    }
        input {
            color: transparent;
            appearance: none;
            position: relative;
            height: 18em;
            width: 13.3em;
        }
    
    section {
        height: 15em;
        width: 11em;
        border-radius: 2em;
        margin: .5em auto .5em auto;
    }
    img{
        position: absolute;
        width: 11em;
        height: 15em;
        border-radius: 2em;
    }

}
 
#series-page{
    margin-bottom: 11em;
}

#filtermsg{
    margin-top: 1em;
    color: var(--txt-color);
    font-size: 1.5em;
    text-align: center;
    text-decoration: underline 4px red;
}


.hidden{
    display: none;
}
````

## Navbar css before
````css
.navbar{
    position: fixed;
    top: 91%;
    width: 100%;
    height: 150px;
    background: $bg-gradient;
    text-align: center;
    border-top: 2px solid black;

    a{
        display: inline-block; 
        width: 50px;
        height: 50px;
        margin: 10px 30px 0px 30px;
        color: $text-color;
        text-decoration: none;
        font-weight: bold;
        text-align: center;
    }

    img{
        width: 50px;
    }   
}   

````

## navbar ccs after
````css
// navbar

.navbar{
    position: fixed;
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    width: 100%;
    bottom: 0;
    background-color: $bg-rose;
    -webkit-box-shadow: 0px -5px 5px 0px rgba(0,0,0,0.25);
    -moz-box-shadow: 0px -5px 5px 0px rgba(0,0,0,0.25);
    box-shadow: 0px -5px 5px 0px rgba(0,0,0,0.25);

    a {
        display: flex;
        flex-direction: column;
        align-items: center;
        padding: .5em;
        color: $text-color;
        text-decoration: none;
        font-weight: 600;

        img {
            width: 50%;
            margin-bottom: .25em;
        }
    }
}   
````



## Progressive Enhancement
I have also added a bit of Progressive Enhancement on my page. At the top of the page a message will be displayed that says: Please select one or more shows. This message will disappear when a show is select, and reappear if none are selected.
````javascript

const shows = document.querySelectorAll(".series")
const checkbox = document.querySelectorAll(".checkbox")
const msg = document.querySelector("#filtermsg")
let checkedStyles = 0

console.log(shows)
console.log(checkbox)

shows.forEach(element => {
    element.addEventListener('click', () => {
        checkbox.forEach(element => {
            if(element.checked == true){ 
                checkedStyles++;
            }
            else{}; // anders stijl naar beneden}
            })
            check();                                                   
        })
    console.log(checkedStyles)
    checkedStyles = 0
})




function check (){ // check funtie
    console.log(checkedStyles)
    if(checkedStyles > 0){ // als er geen stijl is geselecteerd. Haal dan de classlist hidden weg
        msg.classList.add("hidden")
        checkedStyles = 0;
    } 
    else{
        msg.classList.remove("hidden")  // als er wel een stijl is geselecteerd voeg dan de classlist hidden toe
        checkedStyles = 0;
    }   
}   
````
