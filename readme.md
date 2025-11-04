
const dropdowns = document.querySelectorAll(".dropdown select");  
const btn = document.querySelector("form button");
const fromCurr = document.querySelector(".from select");
const toCurr = document.querySelector(".to select");


const dropdowns = document.querySelectorAll(".dropdown select");
const btn = document.querySelector("form button");
const fromCurr = document.querySelector(".from select");
const toCurr = document.querySelector(".to select");
const msg = document.querySelector(".msg");
for (let select of dropdowns){
    for(let currcode in countryList){
        let newOption = document.createElement("option");
        newOption.innerText = currcode;
        newOption.value = currcode;
        if (select.name === "from" && currcode === "USD"){
            newOption.selected = "selected";
        }
        else if (select.name === "to" && currcode ==="INR") {
            newOption.selected = "selected";
        }       
        select.append(newOption);
    }
    select.addEventListener("change" ,(evt) =>{
        updateFlag(evt.target)
    });
}

const updateFlag = (e) => {
    // console.log(e);
    let currcode = e.value;
    // console.log(currcode);
    let countryCode = countryList[currcode];
    let newsrc = `https://flagsapi.com/${countryCode}/shiny/64.png`;
    let img = e.parentElement.querySelector("img");
    img.src = newsrc;
}

btn.addEventListener("click" ,async (e) => {
    e.preventDefault();
    let amount = document.querySelector(".amount input");
    // console.log(amount);
    let amtval = amount.value;    //this leads to <input type="number" id="amount" placeholder="Enter Amount">
    // console.log(amtval);       //this leads to actual entered amount in the input tag
    if(amtval === "" || amtval < 1){
        amtval = 1;
        // console.log(amtval);
        amount.value = "1";
        // console.log(amount.value);
    }
    // console.log(fromCurr , toCurr);              //this gives the element
    console.log(fromCurr.value , toCurr.value);  //this gives the actual value 

    // const URL = `${BASE_URL}/${fromCurr}/${toCurr}.json`;  //this gives the country ids
    // const URL = `${BASE_URL}/${fromCurr.value.toLowerCase()}/${toCurr.value.toLowerCase()}.json`;     //this gives the actual country currency
    
    const URL = `${BASE_URL}?from=${fromCurr.value}&to=${toCurr.value}`;

    let response = await fetch(URL);
    let data = await response.json();
    // console.log(response);
    console.log(data);

}); 