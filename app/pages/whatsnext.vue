<script setup lang="ts">
useSeoMeta({
    title: "What's Next | Husky Robotics"
});

//features of what a project can have
interface Project {
	tab: string;
	title: string;
	description: string;
	image?: string;
	imageAlt?: string;
}

//list of projects
const projects: Project[] = [
	{
		tab: "Project A",
		title: "Coming soon!",
		description: "Coming soon!",
		imageAlt: "Describe the image for project A."
	},
	{
		tab: "Project B",
		title: "Coming soon!",
		description: "Coming soon!"
	},
	{
		tab: "Project C",
		title: "Coming soon!",
		description: "Coming soon!"
	},
	{
		tab: "Project D",
		title: "Project title",
		description: "Coming soon!"
	}
];

// Which project is selected by the user
const selected = ref(0);
</script>

<template>
	<main class="bg-white text-black">

		<!-- HERO (gray placeholder, swap for an image later) -->
		<section class="flex h-75 items-end bg-[#d9d9d9] pb-6 md:h-[454px]">
			<RoboticsContainer class="w-full">
				<h1 class="text-6xl font-bold">What’s Next</h1>
			</RoboticsContainer>
		</section>

		<!-- INTRO -->
		<section>
			<RoboticsContainer class="py-10">
				<p class="mx-auto max-w-4xl text-center text-sm">
					Coming soon!
				</p>
			</RoboticsContainer>
		</section>

		<!-- PROJECT TABS + CONTENT -->
		<section>
			<RoboticsContainer class="pb-16">
				<div class="flex flex-wrap justify-center gap-x-12 gap-y-4 md:gap-x-20">
					<button
						v-for="(project, index) in projects"
						:key="index"
						class="cursor-pointer text-2xl underline"
						:class="index === selected ? 'font-bold' : 'font-normal'"
						@click="selected = index"
					>
						{{ project.tab }}
					</button>
				</div>

				<!-- content for the selected project (only one shows at a time) -->
				<div class="pt-12">
					<template v-for="(project, index) in projects" :key="index">
						<div v-if="index === selected" class="space-y-6">
							<h2 class="text-2xl font-bold">{{ project.title }}</h2>
							<p>{{ project.description }}</p>
							<img
								v-if="project.image"
								:src="project.image"
								:alt="project.imageAlt"
								class="aspect-video w-full object-cover"
							/>
						</div>
					</template>
				</div>
			</RoboticsContainer>
		</section>
	</main>
</template>