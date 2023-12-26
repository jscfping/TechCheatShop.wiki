

# 給GPT看的檔案目錄和檔案
```js
const fs = require('fs');
const path = require('path');

function listFiles(dir, filelist) {
    let files = fs.readdirSync(dir);
    filelist = filelist || [];

    files.forEach(file => {
        let filepath = path.join(dir, file);
        if (fs.statSync(filepath).isDirectory()) {
            filelist = listFiles(filepath, filelist);
        } else {
            filelist.push(filepath);
        }
    });

    return filelist;
}




function generateDirectoryTree(dir, prefix = '') {
    let tree = '';
    let items = fs.readdirSync(dir);

    // 分別收集資料夾和檔案
    let directories = [];
    let files = [];

    items.forEach(item => {
        let filepath = path.join(dir, item);
        if (fs.statSync(filepath).isDirectory()) {
            directories.push(item);
        } else {
            files.push(item);
        }
    });

    // 先處理資料夾並遞迴進入子目錄
    directories.forEach((directory, index) => {
        let isLastDirectory = index === directories.length - 1 && files.length === 0;
        let newPrefix = prefix + (isLastDirectory ? '└── ' : '├── ');
        let nextPrefix = prefix + (isLastDirectory ? '    ' : '│   ');
        tree += newPrefix + directory + '\n';
        tree += generateDirectoryTree(path.join(dir, directory), nextPrefix);
    });

    // 再處理檔案
    files.forEach((file, index) => {
        let isLastFile = index === files.length - 1;
        tree += prefix + (isLastFile ? '└── ' : '├── ') + file + '\n';
    });

    return tree;
}




function writeToFile(directoryPath, outputPath, filelist, excludes) {
    let stream = fs.createWriteStream(outputPath);

    // 首先寫入目錄結構
    let tree = generateDirectoryTree(directoryPath);
    stream.write(tree + '\n\n');

    // 接著寫入檔案內容
    filelist.filter(f => !excludes.some(e => f.endsWith(e))).forEach(filepath => {
        let content = fs.readFileSync(filepath, 'utf8');
        stream.write(`\`\`\`${filepath}\n${content}\n\`\`\`\n\n`);
    });

    stream.end();
}


const dir = '.';
let filelist = listFiles(dir);
writeToFile(dir, './gpt.txt', filelist, [".dll", ".exe", ".bin"]);
```





























