1. Открыть папку, где лежит проект. И от туда запустить командную строку (cmd)
2. Ввести `npm instal -g @angular/cli`
3. После завершения процессов, перейти в папку frontend с помощью команды `cd frontend`
4. Ввести команду `ng generate component _название компоненты_ -module _название модуля_-module\_название модуля_.module`
5. Найти в папке app (C:\Repos\studit\frontend\src\app) папку с названием вашей компоненты и перенести ее в папку нужного модуля > components ( например C:\Repos\studit\frontend\src\app\app-module\components)
6. В папке модуля (например C:\Repos\studit\frontend\src\app\app-module) открыть файл _название модуля_.ts
7. Найти последнюю строчку, начинающуюся с import и поменять `import { TechnologiesComponent } from '../technologies/technologies.component';` на `import { TechnologiesComponent } from './components/technologies/technologies.component';`

