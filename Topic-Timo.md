# Topic

For my topic i chose to work on postprocessors. A postprocessor is used to reduce the size of a file that gets send to the client with help of minifying. A postprocessor alligns and refurbish the given code to have the best possible outcome for today’s browsers. This reduced file size helps to reduce the time the user has to wait for the data to arrive from the server. This means that the app works faster and more efficient. 
 
2 sorts of postprocessors were usefull for our project. A processor for Javascript and a processor for CSS. Since we wrote more CSS than Javascript i have chosen to use a postprocessor for css that minifies the code that gets compiled by SASS. 
I chose to use the npm package postcss since it is well known, has a lot of downloads and i still up to date. With postcss i chose to use cssnano to compile the code. Cssnano takes the css code and runs it through optimisations to ensure that the file that gets send to the client is as small as possible. This process can reduce the file sizes up to 55%.

To install postcss and cssnano simply run the folowing commands:

1. Install the package cssnano from postcss:
````bash
npm install cssnano postcss --save-dev
````

2. Install the postcss runner:
````bash
npm install --save-dev postcss-cli
````

3. Make a config file for cssnano:
````bash
touch postcss.config.js
````

4. For the default settings insert the following code:
````javascript
module.exports = {
    plugins: [
        require('cssnano')({
            preset: 'default',
        }),
    ],
};
````

5. Make a run command in the package.json:
````json
"cssnano": "npx postcss static/styles/input.css > static/styles/output.css"
````

6. Run the command in your terminal:
````bash
npm run cssnano
````

7. If you get an error saying: Npx command not found run the folowwing command:
````bash
npm install npx
````

# Gulp

Added gulp to automate the cssnano run command on sass watch save. 

1. Install the gulp packages for cssnano, sass and postcss:
````bash
npm install gulp-cssnano --save-dev
npm install gulp-sass--save-dev
npm install gulp-rename--save-dev
npm install gulp-postcss--save-dev
````

2. Create the gulpfile.js for configuration:
````bash
touch gulpfile.js
````

3. Added the configuration settings for gulp:
````javascript
const { src, dest } = require("gulp");
const gulp = require ('gulp');
const sass = require('gulp-sass')(require('sass'));
const postcss = require('gulp-postcss');
const cssnano = require('cssnano');
const rename = require('gulp-rename');


gulp.task('cssminify', function(cb){
  return src('./sass/*.scss')
        .pipe(sass().on("error", sass.logError))
        .pipe(dest('./static/styles'))
        .pipe(postcss(cssnano()))
        .pipe(rename({
            extname: '.min.css'
          }))
        .pipe(dest('./static/styles'));
      cb()
});

gulp.task('watch', function(cb){
  gulp.watch('./sass/**/*.scss', gulp.series(['cssminify']));
  // gulp.watch('./**/*.js');
  // gulp.watch('./views/**/*.hbs')
  cb();
})

````

