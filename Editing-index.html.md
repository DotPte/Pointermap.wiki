`var customLabel = {`

`Reference: {`

`label: {`

`text: 'R',`

`color: 'white',`

`}}`

`};`

Here is defined custom labels that can be seen on marker when opening index.html, if you dont want custom labels, just delete that code, if you have defined something else than reference, change `Reference: {` to your thing and change letter if you feels so, also you can change color of text, i feel like white is best.

` var id = markerElem.getAttribute('id');`

`var name = markerElem.getAttribute('name');`

`var address = markerElem.getAttribute('address');`

`var subject = markerElem.getAttribute('subject');`

`var type = markerElem.getAttribute('type');`

`var point = new google.maps.LatLng(`

`parseFloat(markerElem.getAttribute('lat')),`

`parseFloat(markerElem.getAttribute('lng')));`

Here is all what index.html reads from markers.php, its important that it reads everything being saved.

Here is code that shows stuff on infowindow when markers is being clicked

`var infowincontent = document.createElement('div');`

`var strong = document.createElement('strong');`

`strong.textContent = name`
              
`infowincontent.appendChild(strong);`
              
`infowincontent.appendChild(document.createElement('br'));`

That code shows Name
              
`var text = document.createElement('text');`
              
`text.textContent = address`
              
`infowincontent.appendChild(text);`
              
`infowincontent.appendChild(document.createElement('br'));`

That shows address
              
`var text = document.createElement('text');`
              
`text.textContent = subject`
              
`infowincontent.appendChild(text);`
              
`infowincontent.appendChild(document.createElement('br'));`

And finaly that shows id subject, if you have added stuff that is being saved, like phone number you need to add following code,

`var text = document.createElement('text');`
              
`text.textContent = phonenumber`
              
`infowincontent.appendChild(text);`
              
`infowincontent.appendChild(document.createElement('br'));`

This is also in order what is being shown, so if you want to see phone number after name, add that code after part where name is being defined