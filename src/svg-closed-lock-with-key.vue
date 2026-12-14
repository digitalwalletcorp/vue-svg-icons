<!--
UTF-8絵文字🔐(CLOSED LOCK WITH KEY)をイメージしたアイコン
id参照があるため、複数インスタンスでの衝突を避けてuseId()でidを一意化する。
-->
<template>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    class="svg-inline--vue-svg-icons"
    viewBox="0 0 160 160"
    :role="props.title == null ? undefined : 'img'"
    :aria-hidden="props.title == null ? 'true' : undefined"
    :width="props.size"
    :height="props.size"
    :style="iconSizeStyle(props.size)"
  >
    <title v-if="props.title != null">{{ props.title }}</title>
    <defs>
      <!-- 胴: 横方向の明暗で円筒の丸みを出す -->
      <linearGradient :id="bodyId" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0" stop-color="#9c8438" />
        <stop offset="0.22" stop-color="#e3cf80" />
        <stop offset="0.4" stop-color="#f7edbd" />
        <stop offset="0.7" stop-color="#d6c06c" />
        <stop offset="1" stop-color="#9a8236" />
      </linearGradient>
      <!-- 胴の上端を明るく下端を暗くして厚みを出す -->
      <linearGradient :id="bodyShadeId" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0" stop-color="#ffffff" stop-opacity="0.25" />
        <stop offset="0.3" stop-color="#ffffff" stop-opacity="0" />
        <stop offset="0.8" stop-color="#000000" stop-opacity="0" />
        <stop offset="1" stop-color="#000000" stop-opacity="0.18" />
      </linearGradient>
      <linearGradient :id="shackleId" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0" stop-color="#8f969f" />
        <stop offset="0.35" stop-color="#eef1f4" />
        <stop offset="0.7" stop-color="#b3b9c1" />
        <stop offset="1" stop-color="#7d848d" />
      </linearGradient>
      <!-- 鍵: 途中に明るい帯を挟んで金属の照りを出す -->
      <linearGradient :id="keyId" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0" stop-color="#fff2c2" />
        <stop offset="0.25" stop-color="#f7c649" />
        <stop offset="0.45" stop-color="#ffe796" />
        <stop offset="0.7" stop-color="#e9a728" />
        <stop offset="1" stop-color="#c2800f" />
      </linearGradient>
    </defs>

    <!-- 接地影 -->
    <ellipse cx="78" cy="146" rx="62" ry="4" fill="#000000" opacity="0.13" />

    <!-- ツル(胴の裏から出るU字)。胴の中心x=62に揃える -->
    <path d="M30.5 74 V51 a31 31 0 0 1 62 0 V74" fill="none" stroke="#6f767f" stroke-width="15" />
    <path d="M30.5 74 V51 a31 31 0 0 1 62 0 V74" fill="none" :stroke="`url(#${shackleId})`" stroke-width="11" />
    <!-- 胴の影・胴・胴の上下の明暗。辺をわずかに膨らませて樽型にする -->
    <path :d="BODY" fill="#000000" opacity="0.14" transform="translate(3 3)" />
    <path :d="BODY" :fill="`url(#${bodyId})`" stroke="#8f7a2e" stroke-width="1.5" />
    <path :d="BODY" :fill="`url(#${bodyShadeId})`" />
    <!-- 横溝(胴の膨らみに沿って曲げる) -->
    <g fill="none" stroke="#9c843a" stroke-width="2" opacity="0.6">
      <path d="M20.5 83 Q61.5 78 102.5 83" />
      <path d="M20.5 131.5 Q61.5 136.5 102.5 131.5" />
    </g>
    <g fill="none" stroke="#fff7d6" stroke-width="1.5" opacity="0.6">
      <path d="M20.5 85 Q61.5 80 102.5 85" />
      <path d="M20.5 133.5 Q61.5 138.5 102.5 133.5" />
    </g>
    <!-- 鍵穴 -->
    <circle cx="61.5" cy="101.5" r="7" fill="#3b3320" />
    <path d="M58 104.5 H65 L67.5 119 H55.5 Z" fill="#3b3320" />

    <!-- 鍵の影 -->
    <g transform="translate(3 3)" opacity="0.18">
      <path :d="KEY_HEAD" fill-rule="evenodd" fill="#000000" />
      <path d="M114 66.5 H132.5 V134.5 H114 Z" fill="#000000" />
    </g>
    <!-- 鍵: 軸と歯 -->
    <path
      d="M114 66.5 H132.5 V132.5 Q123.5 141 114 132.5 V124.5 H102.5 V115 H114 V107 H106 V97.5 H114 Z"
      :fill="`url(#${keyId})`"
      stroke="#b07a10"
      stroke-width="1.5"
      stroke-linejoin="round"
    />
    <!-- 鍵: 頭(穴はevenoddで抜く) -->
    <path :d="KEY_HEAD" fill-rule="evenodd" :fill="`url(#${keyId})`" stroke="#b07a10" stroke-width="1.5" />
    <!-- 鍵の光沢: 頭の反射と軸の左縁のハイライト -->
    <path d="M105 40 a20.5 20.5 0 0 1 27 -12.5" fill="none" stroke="#ffffff" stroke-width="4" stroke-linecap="round" opacity="0.75" />
    <path d="M134.5 62.5 a18.5 18.5 0 0 0 9.5 -10.5" fill="none" stroke="#ffffff" stroke-width="2" stroke-linecap="round" opacity="0.45" />
    <line x1="116.5" y1="77" x2="116.5" y2="95.5" stroke="#ffffff" stroke-width="2" stroke-linecap="round" opacity="0.6" />
    <!-- 軸の溝(濃い線と明るい線の組) -->
    <line x1="124.5" y1="77" x2="124.5" y2="128.5" stroke="#b07a10" stroke-width="2" stroke-linecap="round" />
    <line x1="126.5" y1="77" x2="126.5" y2="128.5" stroke="#fff0b8" stroke-width="1.2" stroke-linecap="round" opacity="0.8" />
  </svg>
</template>

<script setup lang="ts">
import { useId } from 'vue';
import { iconSizeStyle } from '@/internal/icon-size';

interface Props {
  /** 表示サイズ(高さ)。数値はpxとして扱う */
  size?: number | string;
  /** 読み上げ名。指定するとrole="img"と<title>を出力する。未指定なら装飾アイコンとして扱う */
  title?: string;
}
const props = withDefaults(defineProps<Props>(), {
  size: '1.2em'
});

const uid = (useId() ?? 'lk').replace(/[^a-zA-Z0-9_-]/g, '') || 'lk';
const bodyId = `closed-lock-with-key-body-${uid}`;
const bodyShadeId = `closed-lock-with-key-body-shade-${uid}`;
const shackleId = `closed-lock-with-key-shackle-${uid}`;
const keyId = `closed-lock-with-key-key-${uid}`;

/** 胴の輪郭(上下左右の辺をわずかに膨らませた樽型) */
const BODY = 'M20.5 72 Q61.5 65.5 102.5 72 Q113 74 113 86 Q115 107 113 127.5 Q113 141 100.5 143 Q61.5 150 22.5 143 Q10 141 10 127.5 Q8 107 10 86 Q10 74 20.5 72 Z';
/** 鍵の頭(外周の円と穴の円) */
const KEY_HEAD = 'M123.5 24 a24.5 24.5 0 1 1 0 49 a24.5 24.5 0 1 1 0 -49 Z M123.5 39 a9.5 9.5 0 1 0 0 19 a9.5 9.5 0 1 0 0 -19 Z';
</script>
