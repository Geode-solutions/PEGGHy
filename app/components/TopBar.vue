<script setup lang="ts">
import ViewersLayoutSwitcher from "@ogw_front/components/Viewers/ViewersLayoutSwitcher";
import { consola } from "consola";
import logoPegghy from "@/assets/img/pegghy.png";

const $route = useRoute();
const $router = useRouter();
const isPartnersPage = ref(false);

const icon = computed(() => ($route.path === "/partners" ? "ph-house" : "ph-info"));

function updateRouteState(): void {
  isPartnersPage.value = $route.path === "/partners";
  consola.debug("Route:", $route.path, "isPartnersPage:", isPartnersPage.value);
}

onMounted(() => {
  updateRouteState();
  $router.afterEach(updateRouteState);
});

watch(
  () => $route.path,
  (newPath) => {
    consola.debug("Route changed to:", newPath);
    updateRouteState();
  },
  { immediate: true },
);

function navigate(): void {
  const path = isPartnersPage.value ? "/" : "/partners";
  consola.debug("Navigating to:", path);
  $router.push(path);
}
</script>

<template>
  <v-app-bar :key="$route.path" flat color="transparent" height="75" :elevation="0" z-index="3">
    <v-row class="mr-8 ml-8 align-center">
      <v-img :src="logoPegghy" max-height="60" max-width="60" contain draggable="false" />
      <v-spacer />
      <!-- The viewers are on the home page: their layout and their camera sync are chosen here -->
      <ViewersLayoutSwitcher v-if="!isPartnersPage" class="mr-4" />
      <v-tooltip>
        <template v-slot:activator="{ props: tooltipProps }">
          <v-btn v-bind="tooltipProps" style="border-radius: 20%" flat icon @click="navigate">
            <v-icon class="icon-style pa-6" :icon="icon" color="white" size="40" />
          </v-btn>
        </template>
        <span>{{ isPartnersPage ? "Home" : "Partners" }}</span>
      </v-tooltip>
    </v-row>
  </v-app-bar>
</template>

<style scoped></style>
