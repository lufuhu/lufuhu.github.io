---
title: 图片转换
description: 支持超过 100 种主要文件格式的图片转换。
sidebar: false
aside: false
lastUpdated: false
editLink: false
pageClass: container-page
---

<IifeContainer
  width="700px"
  :scripts="['/assets/iife/image-magick/index.js']"
  :load="
    (scope) => {
      const module = scope.window.ImageMagick;
      scope.formatOptions = [];
      module.Initialize().then(async () => {
        scope.formatOptions = await module.getFormats();
        console.log(scope.formatOptions)
      });
      scope.image = '';
      scope.filename = '';
      scope.fileBuffer = null;
      scope.uploadImage = async (e) => {
        scope.image = '';
        scope.filename = '';
        scope.fileBuffer = null;
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        scope.filename = file.name.replace(/\.[^.]+$/, '');
        scope.fileBuffer = new scope.window.Uint8Array(await file.arrayBuffer());
        const reader = new scope.window.FileReader();
        reader.onload = () => {
          scope.image = reader.result;
        };
        reader.readAsDataURL(file);
      };
      scope.download = (url, name) => {
        const a = scope.window.document.createElement('a');
        a.href = url;
        a.download = name;
        a.click();
        scope.window.URL.revokeObjectURL(url);
      };
      scope.generate = (format) => {
        module.ImageMagick.read(scope.fileBuffer, image => {
          image.write(format, data => {
            const url = scope.window.URL.createObjectURL(new scope.window.Blob([data]));
            scope.download(url, `${scope.filename}.${format.toLowerCase()}`);
          });
        });
      }
    }
  "
>
  <template #default="{ scope }">
    <Card>
      <FieldGroup>
        <Button class="w-full h-60" as-child variant="outline" :disabled="!(scope.formatOptions && scope.formatOptions.length)">
          <label for="qr-upload" class="flex items-center justify-center w-full h-full cursor-pointer">
            <img v-if="scope.image" :src="scope.image" alt="image" class="max-h-48 w-auto" />
            <span v-else class="h-56 flex items-center justify-center text-sm text-gray-500">请上传图片</span>
          </label>
        </Button>
        <input id="qr-upload" type="file" accept="image/*" class="sr-only" @change="scope.uploadImage" />
        <Marker variant="separator">
          <MarkerContent>转换格式</MarkerContent>
        </Marker>
        <Field>
          <div class="flex flex-wrap gap-3 justify-center">
            <div v-for="item in scope.formatOptions" :key="item.format" :title="item.format.description">
              <Button @click="scope.generate(item.format)" class="w-30" variant="outline" :disabled="!scope.filename">{{ item.format }}</Button>
            </div>
          </div>
        </Field>
      </FieldGroup>
    </Card>
  </template>
</IifeContainer>