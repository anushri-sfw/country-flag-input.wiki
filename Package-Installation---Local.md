## To run the package without publish. Follow the below things

**Step 1** : Create the angular project



**Step 2** : Install the package with file path  `npm i "file:<filpath>"`. After that you can able to see the installed package in package.json file looks like
`"s-flag-input": "file:../country-flag-input/dist/flag-component",`



**Step 3** : In `angular.json` file make the below changes
         
![image](https://user-images.githubusercontent.com/87567079/154219408-0c0e3035-9841-40c3-9ac0-a1dcffbe7f33.png)

`"preserveSymlinks": true,`

![image](https://user-images.githubusercontent.com/87567079/154219471-d9bee871-1db0-44f7-a773-0de17a1760ca.png)

`"options": {
            "sourceMap": {
              "scripts": true,
              "styles": true,
              "vendor": true
            }
          },`




**Step 4** : In `tsconfig.json` file make the below changes

![image](https://user-images.githubusercontent.com/87567079/154219633-9451da84-e8c8-49a5-9219-4b1a493714b5.png)

`  "paths": {
    "@angular/*": [
      "./node_modules/@angular/*"
    ],
    "flag-component": [
      "../flag-component/src/public-api"
    ]
  }`




**Step 5** : That's it, Run the project using `ng serve`



**Note** : Whenever you have changes in the library, You should import the respective module in the module file and run the project.