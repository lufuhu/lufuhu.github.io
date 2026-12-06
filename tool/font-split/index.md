---
title: 字体分包
description: 将字体文件拆分为适合网络分发的版本。
sidebar: false
aside: false
lastUpdated: false
editLink: false
pageClass: container-page
---

<IifeContainer
  width="700px"
  :scripts="['/assets/iife/cn-font-split/index.js', '/assets/iife/fflate/index.js', '/assets/iife/bytes/index.js']"
  :load="
    (scope) => {
      const module = scope.window.CnFontSplit;
      module.Initialize();
      const fontSplit =module.fontSplit;
      const fflate = scope.window.Fflate;
      const bytes = scope.window.Bytes;
      scope.results = '';
      scope.text = '';
      scope.input = null;
      scope.filename = '';
      scope.zipped = null;
      scope.status = '';
      scope.download = () => {
        const a = scope.window.document.createElement('a');
        const blob = new scope.window.Blob([scope.zipped], { type: 'application/zip' });
        a.href = scope.window.URL.createObjectURL(blob);
        a.download = `${scope.filename}.zip`;
        a.click();
        scope.window.URL.revokeObjectURL(a.href);
      };
      scope.upload = async (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        scope.filename = file.name.replace(/\.[^.]+$/, '');
        scope.input = new scope.window.Uint8Array(await file.arrayBuffer());
      };
      scope.generate = () => {
        scope.status = 'running';
        scope.results = '';
        scope.zipped = null;
        const config = { input: scope.input, subsets: [] };
        if (scope.text) {
          const chars = [...new Set(scope.text)].map((c) => c.codePointAt(0));
          const buf = new scope.window.ArrayBuffer(chars.length * 4);
          const view = new scope.window.DataView(buf);
          chars.forEach((cp, i) => view.setUint32(i * 4, cp, true));
          config.subsets.push(new scope.window.Uint8Array(buf));
          config.autoSubset = false;
          config.subsetRemainChars = false;
          config.languageAreas = false;
        }
        fontSplit(config).then((res) => {
          let files = {};
          const namePad = Math.max(...res.map((r) => r.name.length)) + 2;
          res.forEach((item) => {
            files[item.name] = item.data;
            scope.results = `${item.name.padEnd(namePad)}${bytes.format(item.data.length).padStart(10)}\n` + scope.results;
          });
          scope.zipped = fflate.zipSync(files);
          scope.status = 'success';
        }).catch((err) => {
          scope.results = err;
          scope.status = 'error';
        });
      };
    }
  "
>
  <template #default="{ scope }">
    <Card>
      <FieldGroup>
        <Field>
          <Input type="file" @change="scope.upload" />
        </Field>
        <Field>
          <InputGroup >
            <InputGroupTextarea v-model="scope.text" placeholder="请输入要生成子集的文本（可选，为空时直接生成分包）" class="max-h-70"/>
          </InputGroup>
        </Field>
        <Field>
          <Button @click="scope.generate" class="w-full" :disabled="scope.status === 'running'">
            <span v-if="scope.status === 'running'" class="icon-[line-md--loading-twotone-loop] -ml-6 w-4"></span>生成子集
          </Button>
        </Field>
        <Field>
          <CodeBlock class="min-h-70 max-h-[50vh]" :variant="scope.status === 'error' ? 'destructive' : null">
            <CodeBlockHeader>
              <CodeBlockTitle>
                分包结果
              </CodeBlockTitle>
              <CodeBlockActions>
                <Button :disabled="scope.status !== 'success'" variant="link" size="sm" @click="scope.download">
                  <span class="icon-[line-md--download-outline]"></span>打包下载
                </Button>
              </CodeBlockActions>
            </CodeBlockHeader>
            <CodeBlockContent wrap class="data-wrap:wrap-anywhere">
              {{ scope.results }}
            </CodeBlockContent>
          </CodeBlock>
        </Field>
      </FieldGroup>
    </Card>
  </template>
</IifeContainer>