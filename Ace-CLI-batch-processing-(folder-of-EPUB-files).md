
`node ace.js ./RELATIVE/OR/ABSOLUTE/PATH/TO/EPUBS/ --verbose`  

(`--verbose` is optional)

...where the script `ace.js` is:

```javascript
const ACE_ARGS = ["--force", "--outdir", "reports-ace", "--lang", "fr", "--subdir"]; // --verbose
const PAUSE = 1000; // milliseconds

// sudo npm install --unsafe-perm=true -g @daisy/ace@next

const fs = require('fs');
const path = require('path');
const util = require('util');

const execFile = util.promisify(require('child_process').execFile);

(async () => {

console.log(`=== PROCESS ARGS: `, JSON.stringify(process.argv, null, 4));

const dirPath = path.normalize(path.resolve(fs.existsSync(process.argv[2]) ? process.argv[2] : path.join(process.cwd(), process.argv[2])));

console.log(`=== DIR PATH: `, dirPath);

const epubFiles = fs.readdirSync(dirPath, { withFileTypes: true })
    .filter(dirent => dirent.isFile() && path.extname(dirent.name) === ".epub")
    .map(dirent => path.join(dirPath, dirent.name));

console.log(`=== EPUB FILES: `, JSON.stringify(epubFiles, null, 4));

const sep = "#".repeat(100);
for (const epubFile of epubFiles) {
    console.log(sep);
    console.log(sep);
    console.log(sep);
    console.log(`=== EPUB FILE: [${epubFile}]`);

    const args = process.argv.slice(3).concat(ACE_ARGS, [epubFile]);
    console.log(`=== ACE ARGS: `, JSON.stringify(args, null, 4));

    try {
        const { stdout, stderr } = await execFile('ace', args);
        console.log(stdout);
        console.log(stderr);
    } catch (err) {
        console.log(err.stdout);
        console.log(err.stderr);
        delete err.stdout;
        delete err.stderr;
        console.log(`=== ACE ERROR: `, err);
    }

    await new Promise((resolve, reject) => {setTimeout(() => {resolve();}, PAUSE);});
}

})();
```